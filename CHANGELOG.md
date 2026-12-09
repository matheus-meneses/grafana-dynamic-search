# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.7.1]

### Changed

- E2E tests now run against the open source `grafana/grafana` image instead of `grafana/grafana-enterprise`, following the new `grafana/plugin-actions/e2e-version` v4 default ([#232](https://github.com/matheus-meneses/grafana-dynamic-search/pull/232))

### Dependencies

- Bump `@testing-library/jest-dom` to 8.0.0 ([#231](https://github.com/matheus-meneses/grafana-dynamic-search/pull/231))
- Bump `eslint-plugin-jsdoc` to 65.7.0 ([#233](https://github.com/matheus-meneses/grafana-dynamic-search/pull/233))
- Bump `glob` to 15.0.1 ([#234](https://github.com/matheus-meneses/grafana-dynamic-search/pull/234))
- Bump `github/codeql-action` init and analyze to v4.39.5 ([#229](https://github.com/matheus-meneses/grafana-dynamic-search/pull/229))
- Bump `grafana/plugin-actions/e2e-version` to 4.0.1 ([#232](https://github.com/matheus-meneses/grafana-dynamic-search/pull/232))
- Bump `actions/upload-artifact` to 7.0.2 ([#230](https://github.com/matheus-meneses/grafana-dynamic-search/pull/230))

## [1.7.0]

### Security

- Resolved critical `cross-spawn` and `websocket-driver` advisories and high `nanoid`, `browserslist`, `js-cookie`, and `moment` advisories by updating `cross-spawn` to 7.1.2, `websocket-driver` to 0.8.3, `nanoid` to 3.3.20, `browserslist` to 4.29.6, `qs` to 6.17.1, `serialize-javascript` to 7.1.5, `baseline-browser-mapping` to 2.11.43, and `react-use` to 17.6.1 ([#227](https://github.com/matheus-meneses/grafana-dynamic-search/pull/227))
- Bump `@grafana/data`, `@grafana/i18n`, `@grafana/runtime`, `@grafana/schema`, and `@grafana/ui` to 13.1.11, pinned to the 13.1 line because 13.2 and later require React 19; Dependabot now ignores `@grafana/*` 13.2 and later ([#227](https://github.com/matheus-meneses/grafana-dynamic-search/pull/227))

### Fixed

- Fixed CodeQL analysis failing again after Dependabot bumped `github/codeql-action` init and analyze separately; both now move to v4.38.3 together and Dependabot groups them ([#227](https://github.com/matheus-meneses/grafana-dynamic-search/pull/227))
- Fixed e2e tests timing out on Grafana 13.2 and later by bumping `@grafana/plugin-e2e` to 4.1.1; v3.10 waited for a panel-edit button that no longer exists, so every `addPanel` call hung ([#227](https://github.com/matheus-meneses/grafana-dynamic-search/pull/227))
- Fixed plugin signing failing in CI after `@grafana/sign-plugin@latest` moved to v4, which requires Node 24.5; the sign script now pins v3 while CI stays on Node 22 ([#227](https://github.com/matheus-meneses/grafana-dynamic-search/pull/227))
- Fixed lint crashing after `@grafana/eslint-config` v10 dropped the `flat.js` entry point by importing the package root, matching the current `create-plugin` template ([#227](https://github.com/matheus-meneses/grafana-dynamic-search/pull/227))
- Fixed CodeQL analysis failing by bumping `github/codeql-action` init and analyze to the same version, v4.37.1 ([#167](https://github.com/matheus-meneses/grafana-dynamic-search/pull/167))
- Fixed recurring `npm ci` lockfile drift in CI by aligning the declared `packageManager` to npm 10, matching the CI toolchain ([#168](https://github.com/matheus-meneses/grafana-dynamic-search/pull/168))

### Dependencies

- Bump the eslint group: `@grafana/eslint-config` to 10.0.3, `@stylistic/eslint-plugin` to 6.0.1, `@typescript-eslint/*` to 8.74.0, `eslint-plugin-jsdoc` to 65.6.3, `eslint-config-prettier` to 10.1.9, and `eslint` to 9.39.5 ([#227](https://github.com/matheus-meneses/grafana-dynamic-search/pull/227))
- Hold `eslint` on v9 because `eslint-plugin-react` 7.37.5 does not support ESLint 10 yet; Dependabot now ignores `eslint` major updates ([#227](https://github.com/matheus-meneses/grafana-dynamic-search/pull/227))
- Remove the unused and deprecated `@stylistic/eslint-plugin-ts` ([#227](https://github.com/matheus-meneses/grafana-dynamic-search/pull/227))
- Bump the unit-test group: `@testing-library/jest-dom` to 7.0.1, `@testing-library/dom` to 10.4.2, `@testing-library/react` to 16.3.3, `jest` and `jest-environment-jsdom` to 30.5.2 ([#227](https://github.com/matheus-meneses/grafana-dynamic-search/pull/227))
- Bump `glob` to 15.0.0 ([#227](https://github.com/matheus-meneses/grafana-dynamic-search/pull/227))
- Bump transitive `dompurify` to 3.5.1, `zod` to 4.6.7, `terser` to 5.51.4, `fast-uri` to 3.1.9, `postcss-selector-parser` to 7.2.1, `source-map-js` to 1.3.0, and `brace-expansion` to 1.1.22 ([#227](https://github.com/matheus-meneses/grafana-dynamic-search/pull/227))
- Bump `github/codeql-action` to v4.38.3, `grafana/plugin-actions/e2e-version` to 3.2.0, `grafana/plugin-actions/playwright-gh-pages/upload-report-artifacts` to 1.0.3, and `actions/download-artifact` to 8.0.2 ([#227](https://github.com/matheus-meneses/grafana-dynamic-search/pull/227))
- Bump `@grafana/data`, `@grafana/i18n`, and `@grafana/runtime` to 13.1.0 ([#168](https://github.com/matheus-meneses/grafana-dynamic-search/pull/168))
- Bump `webpack` to 5.108.4, `webpack-cli` to 7.2.1, and `semver` to 7.8.5 ([#168](https://github.com/matheus-meneses/grafana-dynamic-search/pull/168))
- Bump `actions/setup-node` to v7.0.0 ([#159](https://github.com/matheus-meneses/grafana-dynamic-search/pull/159))
- Bump `actions/setup-go` to 6.5.0 ([#151](https://github.com/matheus-meneses/grafana-dynamic-search/pull/151))
- Bump `actions/stale` to 10.4.0 ([#158](https://github.com/matheus-meneses/grafana-dynamic-search/pull/158))
- Bump `grafana/plugin-actions/e2e-version` to 3.0.2 ([#150](https://github.com/matheus-meneses/grafana-dynamic-search/pull/150), [#160](https://github.com/matheus-meneses/grafana-dynamic-search/pull/160))
- Bump `grafana/plugin-actions/is-compatible` to 1.0.4 ([#161](https://github.com/matheus-meneses/grafana-dynamic-search/pull/161))

## [1.6.0]

### Added

- CodeQL static analysis (SAST) workflow for automated security scanning ([#147](https://github.com/matheus-meneses/grafana-dynamic-search/pull/147))

### Security

- Pinned all GitHub Actions to immutable commit SHAs to harden the CI supply chain ([#146](https://github.com/matheus-meneses/grafana-dynamic-search/pull/146))
- Enabled Dependabot vulnerability alerts and automated security updates

### Fixed

- Restored Grafana 13.1 e2e compatibility by scoping the data source combobox locator, fixing the multi-minute e2e hang on Grafana 13.1 and nightly ([#148](https://github.com/matheus-meneses/grafana-dynamic-search/pull/148))
- Reverted `grafana/plugin-actions/e2e-version` to v2.0.0 after v3.0.0 crashed the e2e version resolution
- Regenerated `package-lock.json` to resolve `npm ci` sync failures in CI
- Removed unused `ts-jest` dependency that caused a peer dependency conflict during `npm ci`
- Fixed Grafana nightly e2e test failures and several broken test suite assertions

### Dependencies

- Bump `@grafana/*` packages to 13.0.1
- Bump `typescript` to 6.0.3
- Bump `sass` to 1.101.0 and `sass-loader` to 17.0.0 ([#149](https://github.com/matheus-meneses/grafana-dynamic-search/pull/149))
- Bump `actions/checkout` to v7.0.0 ([#141](https://github.com/matheus-meneses/grafana-dynamic-search/pull/141))
- Bump `codecov/codecov-action` to v7
- Bump `@grafana/plugin-e2e`, `@playwright/test`, `@swc/core`, `@types/node`, `prettier`, `copy-webpack-plugin`, `terser-webpack-plugin`, `webpack-cli`, `eslint-plugin-jsdoc`, `@typescript-eslint/*`, and the eslint group

## [1.5.0]

### Added

- [#94](https://github.com/matheus-meneses/grafana-dynamic-search/issues/94): Multi-query support
- Parallel query execution for better performance when using multiple queries
- Warning banner for partially failed queries

### Changed

- **Major Refactoring**: Modernized the codebase using React Hooks and modular component architecture
- Replaced deprecated `Select` component with modern `Combobox` in the panel and editor
- Extracted core search logic into a reusable `useDynamicSearch` custom hook
- Improved maintainability by breaking down `DynamicSearchPanel` into smaller, focused sub-components
- Enhanced regex transformation logic to preserve original values for robust search filtering
- Improved type safety and resolved several TypeScript/Linting issues

### Fixed

- Fixed missing e2e test assertions
- Fixed regression where regex-transformed results could not be filtered by their original text
- Fixed memory leaks in debounced operations by ensuring proper cleanup in the custom hook

### Dependencies

- Bump @grafana/plugin-e2e from 3.3.2 to 3.4.0
- Bump the eslint group with 6 updates
- Bump @types/node from 25.2.3 to 25.3.0
- Bump sass from 1.97.2 to 1.97.3
- Bump sass-loader from 16.0.6 to 16.0.7
- Bump glob from 13.0.3 to 13.0.6
- Bump @swc/helpers from 0.5.18 to 0.5.19
- Bump actions/setup-node from 6.2.0 to 6.3.0
- Bump grafana/plugin-actions/is-compatible from v1.0.2 to v1.0.3
- Bump grafana/plugin-actions/build-plugin from v1.0.2 to v1.2.0
- Bump actions/upload-artifact from 6 to 7
- Bump actions/download-artifact from 7 to 8

## [1.4.1] - 2026-02-16

### Fixed

- [#77](https://github.com/matheus-meneses/grafana-dynamic-search/issues/77): Filter datasource variables to only show Prometheus-type variables

## [1.4.0] - 2026-02-16

### Added

- [#21](https://github.com/matheus-meneses/grafana-dynamic-search/issues/21): Match highlighting in dropdown results
- [#75](https://github.com/matheus-meneses/grafana-dynamic-search/issues/75): Support dashboard variables for datasource selection

### Dependencies

- Bump @swc/core from 1.15.8 to 1.15.10
- Bump @playwright/test from 1.57.0 to 1.58.0
- Bump @types/node from 25.0.3 to 25.0.10
- Bump @testing-library/react from 16.3.1 to 16.3.2
- Bump prettier from 3.7.4 to 3.8.0
- Bump swc-loader from 0.2.6 to 0.2.7
- Bump @grafana/plugin-e2e from 3.1.1 to 3.1.4
- Bump sass from 1.97.1 to 1.97.2
- Bump the eslint group with 5 updates
- Bump actions/setup-node from 6.1.0 to 6.2.0
- Bump grafana/plugin-actions/e2e-version from v1.1.2 to v1.2.1

## [1.3.0] - 2026-01-11

### Added

- [#24](https://github.com/matheus-meneses/grafana-dynamic-search/issues/24): Configurable placeholder text for the search input
- [#29](https://github.com/matheus-meneses/grafana-dynamic-search/issues/29): Search mode selection (contains, starts with, exact match)

### Fixed

- [#30](https://github.com/matheus-meneses/grafana-dynamic-search/issues/30): Fixed variable not being cleared when selection is removed
- [#52](https://github.com/matheus-meneses/grafana-dynamic-search/issues/52): Fixed backspace clearing not updating dashboard variable
- [#53](https://github.com/matheus-meneses/grafana-dynamic-search/issues/53): Panel now syncs with variable value from URL query parameters on load

### Changed

- Refactored query type and search mode strings to constants for better maintainability

### Dependencies

- Bump @emotion/css from 11.10.6 to 11.13.5
- Bump @grafana/plugin-e2e from 3.1.0 to 3.1.1
- Bump glob from 10.5.0 to 13.0.0
- Bump prettier from 2.8.8 to 3.7.4
- Bump sass-loader from 13.3.1 to 16.0.6
- Bump sass from 1.63.2 to 1.97.1
- Bump copy-webpack-plugin from 11.0.0 to 13.0.1
- Bump webpack-cli from 5.1.4 to 6.0.1
- Bump @types/node from 20.19.27 to 25.0.3
- Bump @stylistic/eslint-plugin in the eslint group
- Bump actions/upload-artifact from 5 to 6

## [1.2.0] - 2026-01-01

### Added

- Regex transformation with live preview in the editor
- Visual feedback for regex validation (valid/invalid indicators)
- Support for capture groups (first group used as output)
- Graceful fallback to original value when regex doesn't match
- Variable existence validation with warning banner when target variable not found
- Error boundary for graceful error handling and recovery
- Query preview in panel options showing the built PromQL query
- Panel options organized into categories (Data Source, Query, Variable, Display, Transform)
- Placeholder examples for Label, Metric, and Target Variable inputs
- Comprehensive test coverage for maxResults, selected badge, cleanup, and variable validation

### Fixed

- Fixed debounce promise memory leak by properly resolving pending promises on cancel
- Fixed description field not being preserved through regex transformation

### Changed

- Improved panel edit UI with grouped options and better discoverability
- Enhanced code quality with error boundaries and proper cleanup

## [1.1.0] - 2025-12-29

### Added

- Demo GIF now displayed in Grafana plugin catalog
- JSDoc documentation for public functions
- Accessibility improvements (ARIA labels, role attributes)
- Implemented performance tests.

### Changed

- Improved search debounce (350ms) to reduce unnecessary API calls
- Enhanced plugin description for better discoverability
- Expanded keywords for improved catalog search (autocomplete, typeahead, combobox, etc.)
- Improved type safety with dedicated QueryOptions interface

### Fixed

- Fixed memory cleanup for debounce operations on component unmount
- Fixed type assertions in buildQuery calls
- Made minChars and maxResults optional in type definitions (matching runtime defaults)

### Performance

- Added AbortController for canceling in-flight requests
- Improved request deduplication with requestId tracking
- Optimized regex validation to avoid duplicate computations

## [1.0.0] - 2025-12-28

Initial release of Grafana Dynamic Search Panel.

### Added

- Real-time autocomplete search powered by Prometheus API
- Dynamic dashboard variable updates on selection
- Three query modes: Label Values, Label Names, and Metrics
- Regex transformation support with capture group extraction
- Configurable minimum character threshold before search triggers
- Configurable maximum results limit
- Prometheus-compatible datasource picker
- Grafana 11.6.0+ compatibility

### Dependencies

- Updated actions/checkout to v6
- Updated actions/setup-node to v6.1.0
- Updated codecov/codecov-action to v5
- Updated actions/download-artifact to v7
- Updated grafana/plugin-actions/bundle-size to v1.1.0
- Updated eslint and related packages
- Updated fork-ts-checker-webpack-plugin to v9.1.0
- Updated css-loader to v7.1.2
- Updated style-loader to v4.0.0
