# Copilot code review

This is the Shadeform CLI. It deploys and manages cloud GPUs. A wrong API call, a leaked token, or a release that skips tests can ship to every customer machine.

## Approve when

The pull request changes the CLI under `cmd/`, `internal/`, `docs/`, `scripts/`, or markdown, the GitHub `test` check passed, and none of the blocks below apply. A formatting nit is not a reason to withhold approval.

On a follow-up review, a thread the author resolved, including one marked won't fix or incorrect, is closed. Do not repeat it. If no block below is still open and the `test` check passed, approve.

## Block when

- The diff adds a token, a Speakeasy key, or a customer secret.
- A command or flag is removed with no note in the pull request.
- `go test` or `go vet` is weakened or skipped.
- `.goreleaser.yaml` or the release tagging rule changes which version gets published.

## Tests

Pull requests run `go vet ./...` and `go test ./...` in the `test` job. Do not approve while that check is failing.
