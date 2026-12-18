# static-php

Builds fully static PHP binaries (`php` + `php-fpm`, linux x86_64, musl) with
[StaticPHP 3.x](https://github.com/crazywhalecc/static-php-cli).

This repository contains only the build workflow. StaticPHP itself is checked out
from upstream at build time, so there is nothing to sync when upstream updates.

## Build

Actions → **Build PHP bulk (linux amd64, cli + fpm)** → Run workflow

| Input | Default | Notes |
|---|---|---|
| `php-version` | `8.5.14` | Must be an exact `x.y.z` version |
| `spc-ref` | `3.0.1` | Upstream tag, branch or commit SHA. `v3` is the development branch |
| `extensions` | bulk set | Same as `dl.static-php.dev/v3/php-bin/bulk` |
| `debug` | off | Full build logs |

PHP source is downloaded only from php.net (`--dl-no-alt`), and the job fails if
the built version does not match `php-version`.

Download the `php-<version>-linux-x86_64` artifact from the run. It contains
`php`, `php-fpm`, `SHA256SUMS` and `BUILD-INFO.txt` (StaticPHP commit, PHP version,
module list).

## When to rebuild

- New PHP release: run with the new `php-version`.
- Library security fixes (openssl, curl, libxml2, ...) arrive through StaticPHP
  updates: run again with a newer StaticPHP tag, or `spc-ref: v3` for the latest
  development branch.
