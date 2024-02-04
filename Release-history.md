# Release history (Changelog)

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--## UNRELEASED - Contribute with the next version

### Not available-->

## RELEASED

## [v2.0.2](https://github.com/Dirack/vfsa/releases/tag/v2.0.2) (Beta) - 2024-02-03

Add DevOps functionalities and new tests of parameters.
Generate convergence graphs and test for fixed temp0 and c0

## Added
- 9c9e14c Add convergence graph option for tests with VFSA

## Changed
- 4af13dc [docs](docs directory): Add a contributing file

## Removed
- 1f72747 Stop using travis CI. Use github actions

## Development
- 09fb56d Script to autogenerate release message
- 70c8ff2 Update CD script for changelog generation
- db069ca Move Dockerfile to infra directory and update CI/CD actions
- fece94b Update CI/CD workflows
- 645e120 Add a commit message template and a configuration script

## [v2.0.1](https://github.com/Dirack/vfsa/releases/tag/v2.0.1) (Stable) - 2022-01-07

### CHANGED

  - Code refactoring and unit tests

## [v2.0.0](https://github.com/Dirack/vfsa/releases/tag/v2.0) (Beta) - 2021-01-25

### CHANGED
   - Optimized algorithm using opemmp
   - New usage example: fullParametersOptimization
   - It does the experiment for a set of (t0,m0) pairs
   - Generate a new output: parameters cube for (t0,m0) pairs

### Added

- This changelog file.
- Badges from shields.io of the Madagascar version and of this package release version [73693ed](https://github.com/Dirack/vfsa/commit/73693ed)
- Reproducible paper explaining Kirchhoff modeling Resolve [#13](https://github.com/Dirack/vfsa/issues/13) [a27f1b0](https://github.com/Dirack/vfsa/commit/a27f1b0)

## [v1.1.1](https://github.com/Dirack/vfsa/releases/tag/v1.1.1) (Stable) - 2020-04-09

### Added

- Test vfsa with a multi-layer model Resolve [#6](https://github.com/Dirack/vfsa/issues/6) [9a4cf4b](https://github.com/Dirack/vfsa/commit/9a4cf4b)
- Travis CI automatic test Resolve [#8](https://github.com/Dirack/vfsa/issues/8) [43a58c3](https://github.com/Dirack/vfsa/commit/43a58c3)
- Configure Dockerfile to build new version package [64f2bac](https://github.com/Dirack/vfsa/commit/64f2bac)

## [v1.0.0](https://github.com/Dirack/vfsa/releases/tag/v1.0) (Stable) - 2020-02-25

### Added

- Usage example of sfvfsacrsnh and sfnhcrssurf [d56f81b](https://github.com/Dirack/vfsa/commit/d56f81b)
- Add programs sfvfsacrsnh and sfnhcrssurf [4143d34](https://github.com/Dirack/vfsa/commit/4143d34)
- Added to the [Madasgacar package](https://github.com/ahay/src/tree/master/user/dirack)