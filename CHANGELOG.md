# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.0.0] - 2026-12-14
### Added
- SonarQube Cloud workflow for pushes to `devel` and eligible pull requests targeting `devel`.
- Gitleaks scanning for secrets in the Git revisions included in pushes and pull requests on `devel`.
- Trivy scanning for npm production and development dependencies on `devel`. The workflow fails on high or critical vulnerabilities.
- Unit tests for authentication and request logging middleware, and end-to-end tests for authorization on the update endpoints.

### Changed
- Updated npm packages used by the application and its development tools, including packages installed indirectly.
- CI now runs linting, formatting checks, builds, and tests on Node.js 20, 22, 24, and 26 for pushes to `devel` and pull requests targeting `devel`. The Node.js and SonarQube workflows install dependencies from the lockfile with npm lifecycle scripts disabled.
- Included end-to-end tests in the default Jest suite, switched JavaScript transformation to SWC, and moved coverage output to `reports/coverage`.
- Extended linting and formatting checks to tests and configuration files, and configured ESLint to reject focused Jest tests.

### Fixed
- Restored update controller unit tests, isolated update service tests from the Git checkout and working directory, and fixed Jest resolution of absolute `src/` imports.


## [2.0.6] - 2026-12-01
### Fixed
- Updated direct and transitive dependencies to resolve known npm security vulnerabilities.


## [2.0.5] - 2026-08-07
### Fixed
- Refreshed package-lock.json to pull in patched transitive dependencies.
- Bumped axios to 1.19.0 to fix high-severity prototype pollution and SSRF vulnerabilities.
- Bumped @nestjs packages to 11.1.28 to fix multer denial-of-service vulnerability.


## [2.0.4] - 2026-04-14
### Fixed
- Updated Node.js packages to the latest versions.


## [2.0.3] - 2026-01-22
### Fixed
- Updated Node.js packages to the latest versions.


## [2.0.2] - 2025-09-09
### Fixed
- Upgraded npm packages to the latest versions.


## [2.0.1] - 2024-10-29
### Changed
- Default `LISTEN_HOST` config option value from `localhost` to `127.0.0.1` in order to avoid that with the default configuration the process starts listening only in IPv6 if `localhost` resolves in the `/etc/hosts` file to the IPv6 IP.

### Fixed
- Updated Node.js packages to the latest versions.


## [2.0.0] - 2024-10-19
### Added
- Added fresh_build_start npm run script.
- Added eslint and Prettier checks to CI.

### Fixed
- Updated packages to the last versions.
- Updated npm modules.
- Updated CI with last node versions.
- Delete unused packages.
- Update eslint config file.


## [1.1.0] - 2023-03-09
### Added
- Task in package.json file for TLS certificates update.
- Script for TLS certificate update.

### Fixed
- Update NestJS to version 8.
- Updated npm modules.

### Changed
- If PID file exists, stop before start.


## [1.0.7] - 2020-12-07
### Added
- Logger for store http requests into logs/http.log.
- Middleware for log http requests.
- Store pid in .pid file.
- Npm script for stop process using the pid stored in .pid file.
- SGTERM and SIGINT signal handlers.
- Implement API call for FWCloud Websrv updates (PUT /updates/websrv).
- HTTPS support.
- Unit tests.
- Workflow for Github actions.

## Changed
- Improved compare versions error handling.


## [1.0.6] - 2020-11-25
### Added
- License information.
- Node module child-process-promise.
- Config option for server listen host (default value localhost).
- PUT /updates/api returns immidiatelly and makes update task in background.

### Fixed
- Avoid execution lock while running update command.
- Use child-process-promise module instead of node-cmd.


## [1.0.0] - 2020-11-24
### Added
- Updates controller and service for manage updates requests.
- GET /updates : Returns current and last versions of api, ui and updater.
- PUT /updates/ui : Runs update procedure for fwcloud-ui.
- PUT /updates/api : Runs update procedure for fwcloud-api.
- Authentication middleware.
