# Codex instructions

This is the public TruLayer Go SDK repo. `CLAUDE.md` is the detailed source of truth; read it before making any non-trivial change.

## Scope

- `github.com/trulayer/client-go` core SDK plus optional provider instrumentation submodules.
- Public customer-facing repo. Do not expose private service names, repo paths, planning issues, or private architecture.
- Core module should stay zero-runtime-dependency beyond the standard library.

## Working rules

- Make changes on a feature/fix branch and open a PR to `main`. Never commit directly to `main`.
- Use idiomatic Go: contexts on I/O, table tests, exported godoc for public API, no panics for SDK failures.
- Keep provider-specific dependencies isolated in instrument submodules.
- Keep public exports documented when they change.

## Verification

Run before opening a PR:

```bash
go test -race ./...
go vet ./...
golangci-lint run
go build ./...
```
