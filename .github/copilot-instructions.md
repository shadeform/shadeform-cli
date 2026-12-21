# Copilot code review

This is the Shadeform CLI. It deploys and manages cloud GPUs. A wrong API call, a leaked token, or a release that skips tests can ship to every customer machine.

## Approve when

The pull request changes the CLI under `cmd/`, `internal/`, `docs/`, `scripts/`, `.speakeasy/`, or markdown, the GitHub `test` check passed, and none of the blocks below apply. A formatting nit is not a reason to withhold approval.

`.speakeasy/overlay.yaml` is shared with `shadeform-mcp` and `shadeform-python` and kept byte-identical. Its `x-gram` fields are read only by the hosted MCP server and do not change the CLI.

On a follow-up review, a thread the author resolved, including one marked won't fix or incorrect, is closed. Do not repeat it. If no block below is still open and the `test` check passed, approve.

## Block when

- The diff adds a token, a Speakeasy key, or a customer secret.
- A command or flag is removed with no note in the pull request. That includes an overlay change that drops or renames an operation.
- `go test` or `go vet` is weakened or skipped.
- `.goreleaser.yaml` or the release tagging rule changes which version gets published.

## Tests

Pull requests run `go vet ./...` and `go test ./...` in the `test` job. Do not approve while that check is failing.
