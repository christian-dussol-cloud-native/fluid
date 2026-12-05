# AGENTS.md

Instructions for coding agents, and for humans, working in this repository.

## What this repository is

The companion repository of CNCF Project Focus episode #8: Fluid. The episode relies on the official Fluid tutorials (fluid-cloudnative.github.io/docs), so this repository holds no lab of its own yet: the README and the episode carousel.

## Layout

- `README.md`: what the episode covers and where the labs are.
- `carousel/cncf-project-focus-08-fluid.pdf`: the episode carousel.

If an own lab is added later, follow the lab template (`christian-dussol-cloud-native/lab-template`): `labs/NN-<name>/` with a header, `manifests/`, `scripts/`, a `Makefile` and `VERIFIED.md`.

## Rules

- This repository is published and linked from [christiandussol.dev](https://www.christiandussol.dev). Never move or rename a file without updating the site in the same batch.
- Every output shown in a README comes from a real run. Never invent, shorten or "clean up" an output.
- File names: lowercase kebab-case, no spaces, no `#`.
- Documentation in English. No em dashes.
- Every change goes through a pull request; `main` is protected.
- The state at publication is tagged `published-ep08`.

## Licenses

Code: Apache-2.0 (`LICENSE`). Content: CC BY-SA 4.0 (`LICENSE-content`).
