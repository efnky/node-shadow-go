# node-shadow-go 🔴

A **Go** project with a **frontend `package.json` shadowing it at the repo
root** — the same trap as `node-shadow-python`, different real language.

- Real runtime: `main.go` + `go.mod` (a plain `net/http` server).
- Shadow: a root `package.json` (`name: frontend`) plus `index.html`.

## Expected on deploy
**Detection order sees `package.json` first → the repo is misdetected as a Node
app, even though the real project is Go. Verify the GAP.**

- A detector that probes `package.json` before `go.mod` short-circuits on the
  first match and classifies this as Node.
- The Go entry point (`main.go`) is never considered.
- Expected outcome of this fixture is a **misdetection** (Node instead of Go).
  This is the bug under test — do not "fix" it.

## Run (real runtime)
```bash
go build ./...
go run .
```
