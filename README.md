# GitHub Actions Runner for RISC-V

This repository builds the [GitHub Actions runner](https://github.com/actions/runner) for `linux-riscv64` and publishes it as GitHub releases tagged `v<version>-riscv64-<YYYYMMDDHHMMSS>`. Every build is a new, immutable release. It is built natively on real RISC-V hardware: no emulation, no cross-compilation.

It is maintained by [RISE](https://riseproject.dev/) and is the runner used by [RISC-V GitHub Runners](https://ci.riseproject.dev/), a managed GitHub Actions runner service on RISC-V hardware, free of charge for open source projects. To run your workflows on RISC-V without hosting a runner yourself, install the GitHub App on your [organization](https://github.com/apps/rise-risc-v-runners) or [personal account](https://github.com/apps/rise-risc-v-runners-personal) and set `runs-on: ubuntu-24.04-riscv`.

Based on [Cloud-V-10xE/github-runner-riscv](https://github.com/Cloud-V-10xE/github-runner-riscv).

## Workflows

- `build.yml`: builds one upstream version on a `ubuntu-24.04-riscv` runner and creates the release. Run it manually with `gh workflow run build.yml -f version=<version>`.
- `check-upstream.yml`: runs weekly and triggers `build.yml` for every upstream release >= 2.339.0 that has no release here yet.

Each supported version has a `patches/<version>/` directory with the `*.patch` files applied to upstream and a `nodejs-versions` file listing the Node.js versions to bundle, one per line, downloaded from [unofficial-builds.nodejs.org](https://unofficial-builds.nodejs.org/). The build fails if a Node.js major that upstream bundles is missing from that file.

## Install

```bash
VERSION=2.339.1
TAG=v2.339.1-riscv64  # pick the release tag from https://github.com/riseproject-dev/github-actions-runner/releases
wget https://github.com/riseproject-dev/github-actions-runner/releases/download/$TAG/actions-runner-linux-riscv64-$VERSION.tar.gz
mkdir actions-runner && cd actions-runner
tar xzf ../actions-runner-linux-riscv64-$VERSION.tar.gz
./config.sh --url https://github.com/<org>/<repo> --token <token>
./run.sh
```
