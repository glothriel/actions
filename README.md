# actions

GitHub actions used by [glothriel/wormhole](https://github.com/glothriel/wormhole).

- `go/lint`: sets up Go and runs golangci-lint (v2) with `go/lint/.golangci.yml`.
  Inputs: `go-version`, `golangci-lint-version`, `golangci-lint-concurrency`, `golangci-lint-timeout`.
- `go/test`: sets up Go and runs `go test` with coverage over the existing directories of `go-packages`
  (default `cmd,internal,pkg`). Inputs: `go-version`, `go-packages`.

```yaml
- uses: glothriel/actions/go/lint@master
- uses: glothriel/actions/go/test@master
```
