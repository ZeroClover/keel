## Context

See proposal.md for the problem. Fork state that shapes the approach:

- The four HTTP senders are near-copies: each builds its own `http.Client{Transport: http.DefaultTransport, Timeout: 5s}` in `Configure` and repeats the same `client.Post` / status check in `Send` (`extension/notification/{webhook,mattermost,discord,teams}/*.go`). The accepted status sets already drifted apart (`200/201`, `200/204`, `200/201/202`).
- Senders read their endpoint from env vars in `Configure` (`constants.WebhookEndpointEnv`, `EnvMattermostEndpoint`, `EnvDiscordWebhookUrl`, `EnvTeamsWebhookUrl`); the fork has no `pkg/config`. Upstream's tests (`*_log_test.go`, `pkg/http/webhook_log_redaction_test.go`) build `config.NotificationConfig` and `approvals.New`, so they cannot be cherry-picked.
- The dispatcher logs whatever `Configure` and `Send` return (`notification.go:100`, `notification.go:162`). So a sender that returns an error carrying the URL leaks it even when the sender itself never logs it. `async-notification-delivery` moves the `Send` log into a worker but still logs the returned error.
- `pkg/auth/auth.go` errors flow into three places: the `requireAdminAuthorization` logs (`pkg/http/auth.go:44`, `:70`), the login handler log (`pkg/http/auth.go:121`), and the `/v1/auth/refresh` response body (`refreshHandler` → `response()`, `pkg/http/http.go:220-231`, which writes `err.Error()` to the client).

## Goals / Non-Goals

**Goals:**
- One rule for all four HTTP senders: 2xx = delivered, no redirects, body always closed, endpoint only ever shown as `scheme://host`.
- No credential (endpoint secret, password, bearer token, JWT secret, pull-secret data) in any log or returned error on the paths listed in proposal.md, at any log level.

**Non-Goals:**
- Slack, mail and auditor senders (no endpoint URL, no change in delivery rules).
- The ECR token log (`extension/credentialshelper/aws/aws.go`), owned by `upgrade-go-and-dependencies`.
- Dispatcher retry/queueing (`notification.go`), owned by `async-notification-delivery`.
- A general log-scrubbing hook or formatter. The leaks are a handful of known call sites; fixing them at the source is smaller and testable.

## Decisions

### D1. One shared helper in `extension/notification`, not four copies

Add two small files to the `notification` package:

- `sanitize.go`: `const Redacted = "[REDACTED]"` and `SafeURL(raw string) string`, which returns `scheme://host` (host includes the port, never userinfo) or `Redacted` when the input has no scheme or host. Same contract as upstream `656076b1`.
- `http.go`: `NewHTTPClient(timeout time.Duration) *http.Client` and `PostJSON(client *http.Client, endpoint string, body []byte) error`.
  - `NewHTTPClient` returns a client with the timeout and a transport that wraps `http.DefaultTransport` and deletes the `Location` header from every `3xx` response (D2).
  - `PostJSON` posts the body and closes the body of every response. It returns nil only for `200 <= code < 300`. Otherwise it returns `fmt.Errorf("%s responded %d %s, expected 2xx", SafeURL(endpoint), resp.StatusCode, http.StatusText(resp.StatusCode))`. The status error is built from the code and Go's own status text, not from `resp.Status`, because the server-supplied reason phrase could echo the request URI.
  - On a transport error, `PostJSON` builds a new error, `could not send to <SafeURL(endpoint)>: <reason>`. It never wraps or formats the original error, because Go's error text can quote response data. `net/textproto` reports a malformed response header as `malformed MIME header line: %q` with the whole line, which could be a `Location` echoing the endpoint path. `net/http` returns that before any transport wrapper sees a response, and `*url.Error` adds the full request URL. The reason comes from the first of these typed cases that matches:
    - `timed out`, when the `*url.Error` reports `Timeout()`;
    - the `Error()` of a `*net.DNSError` (`lookup <host> on <server>: <reason>`);
    - the fixed text `TLS certificate verification failed` for a `*tls.CertificateVerificationError`. Its own `Error()` is not used, because it quotes server-supplied certificate names (DNS SANs, subject CN). This case is checked before `*net.OpError`;
    - the `Error()` of a `*net.OpError` (`dial tcp <addr>: connect: connection refused` and similar).

    The DNS and `OpError` texts are built by `net` and `syscall` from addresses, resolver names and fixed messages, never from response bytes, certificate contents or the request URL. Anything else, such as a protocol parse error or a malformed response, gets the fixed reason `request failed`. This keeps the most useful diagnostics (refused, DNS, timeout, and the fact that TLS verification failed) and drops everything that cannot be shown to be safe.

Each sender's `Configure` sets `s.client = notification.NewHTTPClient(timeout)` and its `Send` marshals its own payload and calls `notification.PostJSON`. The `notification` package is already imported by every sender for `RegisterSender`, so no new import edges.

Alternative: upstream's per-sender copies (`9163da76`, `da371cae`, `656076b1`, `e7f78e63`). Rejected because the drift between those copies is the bug being fixed, and four copies need four sets of identical tests. The helper is not an extension point: no interface, no options.

### D2. Reject redirects in all four senders (upstream: webhook and mattermost only)

Upstream `9163da76` sets `CheckRedirect: rejectRedirect` on webhook and mattermost; upstream discord and teams still follow redirects (`git show d510c534:extension/notification/discord/discord.go`, `…/teams/teams.go`). The fork applies it to all four because Go's default redirect handling is wrong for a notification POST in either case:

- `301/302/303`: the client re-issues a GET without the body; the target's `200` makes `Send` return nil although nothing was delivered.
- `307/308`: the client re-POSTs the full payload to whatever host the `Location` names, and the new 2xx check would accept it.

Mechanism: the client never sees a `Location` header on a `3xx`, because the wrapping transport deletes it. `net/http.Client` returns a `3xx` without `Location` as the final response (Go `net/http/client.go`: `if loc == "" { return resp, nil }`), and `PostJSON` reports it as a non-2xx status. Upstream's `CheckRedirect: … http.ErrUseLastResponse` is not used, because Go parses `Location` before it calls `CheckRedirect`. A malformed `Location` such as `https://x/SECRET%zz` would therefore come back as a `*url.Error` whose cause quotes the whole header (`failed to parse Location header "…"`), and that error is logged by the dispatcher. Deleting the header makes the client neither follow nor parse it, so one mechanism covers both problems. The `Location` value is never read or logged, since it may itself carry a secret. Discord's documented webhook URLs (`discord.com/api/webhooks/<id>/<token>`) and Teams Workflows / incoming-webhook URLs are called directly, so the expected impact is on custom or proxied endpoints. That is why the proposal marks it BREAKING.

### D3. Error and log shapes

- `Configure` accepts the endpoint only if `url.ParseRequestURI` succeeds **and** the result has a non-empty `Scheme` and `Host`. Today `ParseRequestURI` also accepts a bare absolute path such as `/hook`, which every later `Send` would fail on. Otherwise `Configure` returns `false` and `could not parse endpoint URL: not a valid absolute URL`, and never wraps the `url.ParseRequestURI` error, which quotes the input. Mattermost's extra `Error` log at `mattermost.go:62-65` is deleted; the dispatcher already logs the returned error with the sender name (`notification.go:100`).
- "sender configured" info logs use `notification.SafeURL(s.endpoint)` under the existing field names (`endpoint`, or `webhook` for teams).
- Upstream's `DebugURL` (a debug-level variant that keeps short path segments and redacts long ones) is not adopted. It guesses at which segments are secret (length ≥ 16 or containing `@`), and `scheme://host` already identifies which endpoint a sender is using.

### D4. Slack is left as it is

Upstream `da371cae` changes `slack.go` in two ways:

- `Send` returns `errors.Join` of per-channel failures. Because the dispatcher retries a sender as a whole, a single failing channel would re-post the notification to every channel that already received it, up to `Attempts` times. That holds both for today's synchronous loop and for `async-notification-delivery`'s worker.
- It adds top-level `MsgOptionText`, which changes how the message renders and has nothing to do with hardening.

Neither is adopted. Slack keeps logging per-channel failures and returning nil, as it does today.

### D5. HTTP API auth and JWT secret

- `pkg/http/auth.go:43-48`: drop the `"pas"` field. Keep `error` and `user`, and fix the message typo (`failed uath` → `authentication failed`).
- `pkg/http/auth.go:70`: `log.WithError(err).Warn("authentication by token failed")`. No token.
- `pkg/auth/auth.go:142-145`: drop the `"token"` field from the malformed-token warning. This is the other way a failed token check logs the token: a token correctly signed with the Keel secret but without a `username` claim.
- `pkg/auth/auth.go:118`: `fmt.Errorf("failed to sign token: %w", err)`, without `string(a.secret)`. With golang-jwt v4.5.1, `SigningMethodHMAC.Sign` fails only for a non-`[]byte` key or an unavailable hash, and neither can happen here. The line is unreachable, so the spec has no scenario for it. It is fixed anyway because the error would reach logs and the `/v1/auth/refresh` response body, and the fix is one line. Verification is by reading the code (task 4.3).

Usernames stay in logs. They are not credentials, and the login handler's "auth failed for user" line is useful.

### D6. Pull secrets: key names instead of data

In `secrets/secrets.go` `getCredentialsFromSecret`:

- the two decode-failure logs (`:161-168`, `:187-194`) drop `secret_data` and keep `error`. `encoding/json` errors quote at most one offending character, never the document.
- the two missing-key logs (`:150-157`, `:174-181`) replace `"data": secret.Data` with `"keys": <sorted key names>`.

`decodeBase64Secret` errors (`base64.CorruptInputError` is an offset; the other is a fixed string) contain no secret material, so `credentialsFromConfig` is unchanged.

### D7. Tests use logrus' own test hook and `t.Setenv`

Log capture uses `github.com/sirupsen/logrus/hooks/test` (part of the logrus module already in `go.mod`, so no new dependency). Each test sets the standard logger to `debug`, adds a `test.Hook`, renders every captured entry with `entry.String()` (message plus fields), and restores the previous level and hooks with `t.Cleanup` (`log.StandardLogger().ReplaceHooks(prev)`). Senders are configured through `t.Setenv(constants.<Env>, url)`, so the redirect tests exercise the client built by `Configure`. A test that builds `&sender{client: &http.Client{}}` directly would bypass the `Location`-stripping transport that `NewHTTPClient` builds. The `pkg/http` tests call `(&TriggerServer{authenticator: auth.New(...)}).requireAdminAuthorization(next)` with `httptest.NewRecorder`. They need no store, providers or `approvals`.

## Risks / Trade-offs

- [An endpoint that only worked through a redirect now fails] → The error names the status (`… responded 308 Permanent Redirect, expected 2xx`) and the host. `readme.md` and `docs/agents/configuration.md` state the rule, and the commit carries a `BREAKING CHANGE:` footer so the release notes show it. The operator fixes it by configuring the final URL.
- [Endpoints answering 2xx codes other than those previously listed were being retried 10× with back-off and are now accepted] → This is the intended fix (upstream issue #827, `202` from asynchronous endpoints).
- [`SafeURL` shows the host, which for a self-hosted webhook could be internal] → The host is not a credential and is already visible in the Deployment spec; it is needed to tell senders apart in logs.
- [TLS failures lose their x509 detail] → The error says `TLS certificate verification failed` but not whether the cause is an unknown authority, an expired certificate or a hostname mismatch, because Go's x509 text quotes server-supplied certificate names and "credentials stay out of logs" (`AGENTS.md`) wins. Operators can see the detail by running `curl -v` or `openssl s_client -connect <host>:443` against the endpoint host.
- [Other credential logs not listed here could exist] → The scope is the call sites found by `grep` for password/token/secret/data fields in `pkg/http`, `pkg/auth`, `secrets` and `extension/notification` (proposal.md lists them). `aws.go` is left to the sibling change.

## Migration Plan

No data or config migration. Deploy as a normal image upgrade; rollback is reverting the commit or the image. Operators whose notification endpoint redirects must update `WEBHOOK_ENDPOINT` / `MATTERMOST_ENDPOINT` / `DISCORD_WEBHOOK_URL` / `TEAMS_WEBHOOK_URL` (chart: `webhook.endpoint`, `mattermost.endpoint`, `discord.webhookUrl`, `teams.webhookUrl`) to the final URL.
