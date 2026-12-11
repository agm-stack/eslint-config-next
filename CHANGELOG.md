# Changelog

All notable changes to this project are documented in this file. It is
maintained by [release-please](https://github.com/googleapis/release-please)
from [Conventional Commits](https://www.conventionalcommits.org/), and the
project follows [Semantic Versioning](https://semver.org/) as described in the
[versioning policy](README.md#versioning-policy).

## [0.1.3](https://github.com/agm-stack/eslint-config-next/compare/v0.1.2...v0.1.3) (2026-12-11)


### Bug Fixes

* **deps:** keep @stylistic/eslint-plugin on 5.x ([#21](https://github.com/agm-stack/eslint-config-next/issues/21)) ([921ba6e](https://github.com/agm-stack/eslint-config-next/commit/921ba6ee99a2a505fa0484f883d09d0ff1761992))

## [0.1.2](https://github.com/agm-stack/eslint-config-next/compare/v0.1.1...v0.1.2) (2026-12-11)


### Bug Fixes

* **deps:** bump typescript-eslint, globals and import resolver ([c99faf3](https://github.com/agm-stack/eslint-config-next/commit/c99faf3bed985000a9fc65bd175f7534ce35829f))
* **deps:** bump typescript-eslint, globals and import resolver ([#18](https://github.com/agm-stack/eslint-config-next/issues/18)) ([833ad62](https://github.com/agm-stack/eslint-config-next/commit/833ad62d36031713ad964571a7269b5e71ca8a7d))

## [0.1.1](https://github.com/agm-stack/eslint-config-next/compare/v0.1.0...v0.1.1) (2026-11-18)


### Bug Fixes

* **deps:** Update dependencies ([#10](https://github.com/agm-stack/eslint-config-next/issues/10)) ([3a010ab](https://github.com/agm-stack/eslint-config-next/commit/3a010ab7f30894ef24f255055bafb3b07014004f))

## 0.1.0

Initial release.

### Features

- Flat config presets: `base`, `typescript`, `react`, `recommended` and `i18n`.
- Next.js layer (`@agm-stack/eslint-config-next/next`) built on `eslint-config-next`.
- Tailwind CSS v4 layer (`@agm-stack/eslint-config-next/tailwind`).
- Custom rule [`no-raw-intl-format`](docs/rules/no-raw-intl-format.md).
- Legacy eslintrc preset (`@agm-stack/eslint-config-next/legacy`) for ESLint 9.
- TypeScript declarations for `eslint.config.ts` users.
