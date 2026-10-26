## Why

The four HTTP notification senders (webhook, mattermost, discord, teams) treat valid deliveries as failures and leak secrets: each accepts only a hand-picked subset of 2xx codes, so an endpoint answering `202 Accepted` or `204 No Content` is retried up to 10 times and then reported as failed; they leave the response body open on non-2xx; they follow redirects, so a `301/302` turns the POST into a body-less GET whose `200` counts as delivered; and they log the full endpoint URL, which for Teams, Discord, Mattermost and most generic webhooks *is* the credential. Credentials also leak through other paths: failed HTTP API authentication logs the attempted password or token, and image pull secrets that fail to decode are logged verbatim. These are known-issue Security entries 2 and 3 (first half) in `docs/agents/known-issues.md`.

Upstream fixed most of the sender part in `9163da76` → `da371cae` → `656076b1` → `e7f78e63` → `d052cf54`. The fork adopts that intent, but not every line: upstream's slack change can cause duplicate messages, upstream's errors from `client.Post` still carry the full URL, and upstream never fixed `secrets/secrets.go`.

## What Changes

- **BREAKING (notification endpoints):** webhook, mattermost, discord and teams no longer follow HTTP redirects. A `3xx` response is now a delivery failure (`… responded 307 Temporary Redirect, expected 2xx`), retried and given up on by the dispatcher like any other failure. An endpoint that relied on a `307/308` redirect (which re-POSTs the body) worked before and stops working; its operator must configure the final URL. `301/302/303` redirects already failed silently before (Go re-issues them as a body-less GET), so they now fail visibly. Upstream added redirect rejection only to webhook and mattermost (`9163da76`); the fork applies it to all four HTTP senders for one consistent rule (see design.md).
- The four HTTP senders treat any `2xx` as delivered (before: webhook/mattermost `200/201`, discord `200/204`, teams `200/201/202`) and close the response body on every response (today `webhook.go:81-87`, `mattermost.go:103-109`, `discord.go:100-106`, `teams.go:133-139` return before `defer resp.Body.Close()` on non-2xx).
- Webhook endpoints are logged and reported only as `scheme://host`: the "sender configured" info logs, the invalid-URL error returned from `Configure` (today it embeds the `url.ParseRequestURI` error, which echoes the input), mattermost's extra invalid-endpoint log (`mattermost.go:62-65`), and the `*url.Error` returned by `client.Post` on network failure (it embeds the full URL and is logged by `notification.go:162`; upstream does not fix this). Delivery errors are rebuilt from safe parts only: the status code with Go's status text, and typed transport reasons. They never include the server's reason phrase, a `Location` value or Go's quoted parse errors, any of which can echo the endpoint path back into the log.
- Slack is not changed. Upstream `da371cae` made `Send` return `errors.Join` of per-channel failures (one bad channel makes the dispatcher retry the whole sender, re-posting to channels that already succeeded) and added top-level `MsgOptionText` (a rendering change unrelated to hardening). Neither is adopted.
- HTTP API authentication never logs credentials: `pkg/http/auth.go:43-48` stops logging the Basic-auth password, `pkg/http/auth.go:70` stops logging the bearer token, `pkg/auth/auth.go:142-145` stops logging a validly signed token that lacks the username claim, and `pkg/auth/auth.go:118` stops embedding the JWT signing secret in its error. HMAC signing with a `[]byte` key cannot fail with golang-jwt v4.5.1, so that path is unreachable today, but the error would be logged by both auth branches and written to the client by `refreshHandler` via `response()`. The fix is one line on the same path, and the spec does not cover it because no behavior can be observed.
- Image pull secret handling never logs secret contents: `secrets/secrets.go` drops `secret_data` from the two decode-failure logs (`:161-168`, `:187-194`) and replaces `"data": secret.Data` (the whole Secret map) in the two missing-key logs (`:150-157`, `:174-181`) with the list of key names.
- Same commit: delete known-issue Security bullet 2 and the first half of bullet 3; update `docs/agents/configuration.md` and `docs/agents/extending.md`.

## Capabilities

### New Capabilities
- `credential-redaction`: which credentials Keel must keep out of its logs and error messages, and what it logs instead: notification endpoint URLs (including response data echoed into delivery errors), HTTP API passwords and tokens, and image pull secret data. The ECR token log handled by `upgrade-go-and-dependencies` would belong here too, but that change is not required to touch this spec.

### Modified Capabilities
- `notifications`: ADDED requirements "HTTP Sender Success Statuses" (any 2xx is delivered) and "HTTP Sender Redirect Handling" (redirects are not followed; a 3xx is a failure); slack is unchanged. The existing "Notification Sender Registry" requirement is not modified.

## Impact

- Code: `extension/notification/` (new `sanitize.go` and `http.go`; `webhook`, `mattermost`, `discord`, `teams` senders), `pkg/http/auth.go`, `pkg/auth/auth.go`, `secrets/secrets.go`. No change to `extension/notification/notification.go`, `slack.go`, `mail.go`, `auditor.go`.
- Tests: new log-capture tests per sender, for `pkg/http` auth middleware, `pkg/auth` and `secrets`; upstream's `*_log_test.go` files depend on `pkg/config` and `approvals`, which the fork does not have, so they are rewritten with `t.Setenv` and fork helpers instead of cherry-picked.
- Users: endpoints that redirect (see BREAKING above). No env var, chart value or API change. No new dependency; builds stay CGO-free.
- Docs: `docs/agents/known-issues.md`, `docs/agents/configuration.md`, `docs/agents/extending.md`.

## Interacts with

- `async-notification-delivery` also edits the `notifications` spec and `extension/notification/notification.go`. This change only ADDs a requirement to that spec, touches none of its existing requirements, and does not edit `notification.go`, so either change can be archived first. With async delivery, sender errors are logged by the worker instead of the synchronous loop; the redaction here applies to whatever logs them.
- `upgrade-go-and-dependencies` fixes the ECR-token half of known-issue Security bullet 3 (`extension/credentialshelper/aws/aws.go`). This change does not touch `aws.go`; tasks.md says how to edit bullet 3 depending on which change lands first.
