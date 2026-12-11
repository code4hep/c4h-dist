# CODE4hep Distribution

This repository builds and distributes the Code4hep software stack: Spack, the
Spack environment `code4hep_env` with Code4hep and all its dependencies, and the
container images that contain them. The Spack packages themselves live in
[c4h-spack-packages](https://github.com/code4hep/c4h-spack-packages).

## Images and build cache

| Name | Content | Tags |
|---|---|---|
| `ghcr.io/code4hep/c4h-base` | AlmaLinux 9 with the system packages (`Dockerfile.base`) | `latest`, `sha-<commit>` |
| `ghcr.io/code4hep/c4h-full` | `c4h-base` plus Spack and `code4hep_env` installed in `/opt` (`Dockerfile.full`) | `latest`, `sha-<commit>`, `pkgs-<c4h-spack-packages commit>` |
| `oci://ghcr.io/code4hep/c4h-buildcache` | Spack binary build cache of all packages | |

`sha-` tags refer to the commit of this repository, `pkgs-` tags to the commit of
c4h-spack-packages the image was built from (set for builds triggered from there).

## Workflows

- **Base image** (`.github/workflows/base.yaml`): builds `c4h-base` when
  `Dockerfile.base` changes on `main` (or when started manually) and pushes it.
  Afterwards it starts the full-image workflow, because the system packages are
  externals of the Spack installation. A push that changes both images is
  therefore built once, by that run; the full-image run started by the push
  itself skips its build, since it would use the old base image.
- **Full image** (`.github/workflows/full.yaml`): runs
  - when c4h-spack-packages is pushed to `main` (dispatched from there with the
    pushed commit as `packages_ref`),
  - when the files used for the full image change on `main`,
  - manually, with an optional `packages_ref` (branch, tag or commit).

  It has four jobs:
  1. `fill` installs the stack in the `c4h-base` container, building whatever is
     missing from the build cache, and pushes all packages to the cache.
  2. `image` builds `c4h-full`, which then only installs binaries from the cache,
     and pushes it under its `sha-` tag.
  3. `smoke-test` checks the run-time environment (`cmsRun`, Python
     configuration), creates a development area with `c4hinit`, checks that only
     Code4hep was rebuilt in it, and runs the Code4hep tests.
  4. `publish` moves `latest` (on `main`) and sets the `pkgs-` tag once the smoke
     test passed.

Pull requests build both images but push neither; pull requests from branches of
this repository do push binaries to the build cache. The workflows only run in
the code4hep repository (including for pull requests to it), not in forks.

### Why the build cache and the resumable fill exist

Building the full stack from source exceeds the 6 h GitHub job limit on a 4-core
runner. Binaries are therefore cached in an OCI build cache
(`oci://ghcr.io/code4hep/c4h-buildcache`). The `fill` job builds whatever is
missing for about 5 h 20 min, pushes all finished packages even when it runs out
of time, and re-dispatches the workflow (up to 6 attempts) until everything is
cached. The image build then only installs binaries from the cache. Both use
`scripts/install-stack.sh` with the same configuration, so the package hashes,
and therefore the cache hits, are identical.

## Policies

- **Target:** all packages are built for the portable `x86_64_v3` target (AVX2,
  no AVX-512), so the image and the binary cache work on any GitHub runner and
  most user machines. This is enforced with
  `packages: all: require: [target=x86_64_v3]`. A plain `target:` list is only a
  preference in Spack 1.0 and loses to reusing existing binaries. The image build
  checks that every Spack-built package has this target.
- **Versions:** HEP-specific versions are pinned in c4h-spack-packages; only the
  compiler and Python basics are pinned in `spack.yaml` here. The image contains
  the newest date version of Code4hep defined in c4h-spack-packages, so a Code4hep
  release is made by adding its version there. Spack's concretizer prefers
  reusing cached binaries over newer versions, so `code4hep`, `c4h-common` and
  `stitched` are excluded from reuse in `spack.yaml`; packages that should
  likewise always be at their newest version need to be added there. Spack itself (`v1.0.0`) and
  Spack's builtin package repository (a fixed commit) are pinned in
  `scripts/install-stack.sh`.
- **Configuration scope:** compilers, mirrors, repositories and the bootstrap
  location are written to Spack's *site* scope (`/opt/spack/etc/spack`), because
  GitHub container jobs override `HOME` and would not see the user scope.

## Using the release

```bash
podman run -it ghcr.io/code4hep/c4h-full:latest
c4henv            # sets up the run-time environment of code4hep_env
cmsRun --help
```

The image contains the commands from
[c4h-common](https://github.com/code4hep/c4h-common) (`c4hinit`, `c4henv`,
`c4hbuild`, `c4htest`), installed as a Spack package of the environment. Login
shells (bash and tcsh) set them up through `/etc/profile.d/c4h.sh` and
`/etc/profile.d/c4h.csh`. Activating `code4hep_env` alone does not set up the
run-time environment.

## Developing Code4hep

```bash
c4hinit myarea --fork myuser
cd myarea
c4henv
c4hbuild
c4htest
```

See the [c4h-common README](https://github.com/code4hep/c4h-common#readme) for
the commands and their options. As they are independent of the image version, a
local clone of c4h-common can also be used, to get changes before they reach a
new image.
