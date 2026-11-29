# go-hamadryad.github.io

Landing page of the [go-hamadryad](https://github.com/go-hamadryad) organisation,
published at <https://go-hamadryad.github.io/>. Built with Hugo and the shared design
of [go-fleettools/landingkit](https://github.com/go-fleettools/landingkit), a Hugo
module pinned in `go.mod`.

The brand colours are read from `static/img/logo.svg`
(`go run github.com/go-fleettools/landingkit/cmd/landingkit brand static/img/logo.svg`).
One card per repository is listed in `hugo.toml`; the `ci` workflow fails if one is
missing from the page. The page explains the name (the king cobra and the tree-bound
nymph, with their sources) and the motivation.

```sh
hugo server
```
