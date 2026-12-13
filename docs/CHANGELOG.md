# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Table of contents

- [[Unreleased]](#unreleased)
- [[1.4.1] - 2026-12-13](#141---2026-12-13)
- [[1.4.0] - 2026-11-15](#140---2026-11-15)
- [[1.3.2] - 2026-10-22](#132---2026-10-22)
- [[1.3.1] - 2026-10-20](#131---2026-10-20)
- [[1.3.0] - 2026-10-13](#130---2026-10-13)
- [[1.2.3] - 2026-10-07](#123---2026-10-07)
- [[1.2.2] - 2026-10-07](#122---2026-10-07)
- [[1.2.1] - 2026-09-27](#121---2026-09-27)
- [[1.2.0] - 2026-09-24](#120---2026-09-24)
- [[1.1.3] - 2026-08-24](#113---2026-08-24)
- [[1.1.2] - 2026-08-19](#112---2026-08-19)
- [[1.1.1] - 2026-08-18](#111---2026-08-18)
- [[1.1.0] - 2026-08-11](#110---2026-08-11)
- [[1.0.3] - 2026-08-03](#103---2026-08-03)
- [[1.0.2] - 2026-07-29](#102---2026-07-29)
- [[1.0.1] - 2026-07-22](#101---2026-07-22)
- [[1.0.0] - 2026-07-22](#100---2026-07-22)

## [Unreleased]

## [1.4.1] - 2026-12-13

### Changed

- Docs: `docs/CONFIGURATION.md` table of contents lists the "Symfony Beacon" subsection (REQ-DOCS-005).
- PHP 8.6: `composer.json` allows PHP below 8.7 (was below 8.6). CI adds a forward-compatibility workflow with a
  PHP 8.6 cell and a Symfony 8.2 cell (both stable, no allowed failures).
- Demo: runs in UiKit's demo platform shell (`nowo-tech/ui-kit-bundle` ^2.60); the demo's own header is gone and the pages use the shell page headers and section cards. The demo gains UiKit (`nowo-tech/ui-kit-bundle` ^2.60) and a Playwright suite (`make test-e2e`: layout rules, axe, worker-safe request counter); the hand-written jsDelivr hot-reload script is removed (HotReloadBundle injects the client). Demo only, no bundle change.
- Demo: Symfony 8.2.

## [1.4.0] - 2026-11-15

### Added

- **Worker load readiness (opt-in, Beacon spec 239):** four heuristic rules for Doctrine apps served by long-lived workers, all off by default (see [RULES.md](RULES.md#worker-load-readiness-opt-in)):
  - `NoRollbackAfterNestedBeginRule` (`frankenphp.worker.noRollbackAfterNestedBegin`, parameter `flagRollbackAfterNestedBegin`) — `rollBack()` in a catch/finally after `beginTransaction()`, or after a begin / `wrapInTransaction()` / `transactional()` / ORM `flush()` in the try, including the `isTransactionActive()`-guarded form. In DBAL 4 such a rollback fails with 1305 after a deadlock and leaves the connection nested.
  - `NoFlushInHandWrittenTransactionRule` (`frankenphp.worker.noFlushInHandWrittenTransaction`, `flagFlushInHandWrittenTransaction`) — `EntityManager::flush()` (or a `flush($em)` helper) inside `beginTransaction()`…`commit()` or inside a `wrapInTransaction()` / `transactional()` closure; `*TransactionRunner*` classes are skipped.
  - `NoFlushWithoutClosedManagerRecoveryRule` (`frankenphp.worker.noFlushWithoutClosedManagerRecovery`, `flagFlushWithoutClosedManagerRecovery`) — raw `flush()` in a class with no `isOpen()` / `resetManager()` / recovering helper. Noisy, so it is not part of the new ruleset.
  - `NoUnboundedRecursionRule` (`frankenphp.worker.noUnboundedRecursion`, `flagUnboundedRecursion`) — recursion over children / parent / descendants / replies / subtasks … with no depth parameter and no visited set.
- `ruleset-worker-load.neon`: includes `ruleset-worker.neon` and enables the rollback, flush-in-transaction and recursion rules. Users of `rules.neon` set the parameters instead (see [CONFIGURATION.md](CONFIGURATION.md#worker-load-readiness)).
- Demos `demo/worker/{bad,good}/No{RollbackAfterNestedBegin,FlushInHandWrittenTransaction,FlushWithoutClosedManagerRecovery,UnboundedRecursion}*.php`, `composer demo-worker-load` / `demo-worker-load-good` (CI and `make release-check-demos`).
- Dev dependencies `doctrine/orm`, `doctrine/dbal` and `symfony/console` (test fixtures and demos only; the extension itself still requires only PHPStan).
- CI: a PHP 8.2 `--prefer-lowest` job runs the test suite against the lowest allowed PHPStan, Doctrine and Symfony versions.

### Changed

- **PHPStan floor raised to `^2.1.26`** (was `^2.0`): the new rules use `Type::hasInstanceProperty()` / `getInstanceProperty()`, which PHPStan added in 2.1.26.
- `phpunit.xml.dist` raises `memory_limit` to 1G for the test run (the Doctrine fixtures need more than the php-cli default of 128M).
- README: standard badge line (REQ-DOCS-004) — the Symfony badge (7.4 | 8.0 | 8.1+, the Symfony versions the worker rules and the demo target) takes the sixth slot; the PHPStan 2.x badge moves after Coverage.

## [1.3.2] - 2026-10-22

Rector PHP 8.2, security analysis, tracked demo lock, DataProvider attributes, demo smoke workflow. See [UPGRADING](UPGRADING.md#to-132).

### Changed

- Rector targets the PHP 8.2 floor (`PhpVersion::PHP_82`) (REQ-CS-003).
- `docs/SECURITY.md`: attack surface, threat model, dependency policy and the AI security audit checklist row (REQ-SEC-001 / REQ-SEC-002); `docs/PSR.md` PSR-3 row describes the AST-only extension (REQ-CS-007).
- Tests use `#[DataProvider]` instead of `@dataProvider` docblocks (REQ-TEST-010); new `Demo smoke` workflow (tags, weekly, manual) (REQ-TEST-011).
- Demo: `composer.lock` / `symfony.lock` are tracked (REQ-DEMO-012); `make up` falls back to `.env.example` for the port (REQ-DEMO-005); DNS block commented (REQ-DEMO-009).
- Cursor rule `20-twig-and-public-assets.mdc` added (states that Twig/public assets do not apply) (REQ-IDE-003).

### Fixed

- `.scripts/check-no-cursor-coauthor.sh` also runs inside git worktrees (`.git` file instead of directory).

## [1.3.1] - 2026-10-20

Documentation: wave-1 REQ compliance (README, CONTRIBUTING, issue templates, Spec Kit inventory). See [UPGRADING](UPGRADING.md#to-131).

### Changed

- Documentation: wave-1 REQ compliance — README documentation list order (Roadmap last, extras under Additional documentation), canonical issue templates, CONTRIBUTING Cursor Agent settings (REQ-IDE-006), tables of contents in long docs, SPEC-DRIVEN-DEVELOPMENT rewritten to the REQ-DOCS-013 pattern, full GitHub Spec Kit manual, baseline spec non-goals and validation commands, DEMO-FRANKENPHP production and troubleshooting sections, commented demo `.env.example` and `.gitignore`.

## [1.3.0] - 2026-10-13

### Fixed

- `NoMutableStaticPropertyRule` reports every property of a multi-property declaration (`private static $a, $b;` only reported `$a`) and detects compound assignments (`.=`, `+=`, `??=`, …), reference assignments (`=&`) and `++` / `--` on static properties, not only `=`.
- `NoGlobalStateWriteRule` detects compound assignments (`$GLOBALS['x'] .= …`, `??=`), reference assignments and `++` / `--` on `$GLOBALS`.
- `NoPersistentIniSetRule` also flags the `ini_alter()` alias (messages name the function actually called).

### Changed

- `NoLocaleSetDefaultRule`, `NoSingletonGetInstanceRule` and `NoUnlimitedIoTimeoutRule` now register for `PhpParser\Node\Expr\CallLike` instead of every `Node` (same detection, fewer callbacks). `NoMutableStaticPropertyRule` and `NoGlobalStateWriteRule` keep `Node` because they inspect both statements and expressions.
- PHP-CS-Fixer no longer formats `tests/Fixtures` (it rewrote the constructs under test).

## [1.2.3] - 2026-10-07

### Added

- **`NoPcntlForkRule`:** also flags `pcntl_wait` / `pcntl_waitpid` with a dedicated message (blocking wait on a child from the HTTP worker thread).
- **Docs:** CLI / Messenger / supervisor `ignoreErrors` samples for pcntl/posix hardening identifiers; known gap note for dynamic `FuncCall`.

### Changed

- **`NoMissingResetInterfaceRule`:** fewer false positives on Symfony Form helpers — skip name suffixes `Form`, `FormType`, `TypeExtension`, `DataTransformer`, `DataMapper` and FQCN fragments `/form/`, `/forms/`.

### Notes

- **Consumer action:** re-run PHPStan if you use hardening and/or `flagMissingResetInterface`. See [UPGRADING.md](UPGRADING.md).

## [1.2.2] - 2026-10-07

### Fixed

- **`NoMissingResetInterfaceRule`:** false negative on writes through array elements and nested properties (`$this->items[$k] = …`, `$this->items[] = …`, `$this->counters[$k]++`, `$this->items[$k] ??= …`, `unset($this->items[$k])`, `$this->obj->prop = …`, `=&`) — only a direct `$this->prop = …` was detected, so in-memory per-request caches held in arrays were missed.
- Hardening fixtures: FQ signal constants (`\SIGTERM`, …) for `native_constant_invocation` when CS Fixer runs with `pcntl`/`posix` loaded (CI).

### Changed

- **require-dev:** `igor-php/igor-php` `^0.9.7` → `^0.10.0` (Dependabot).

### Notes

- **Consumer action:** if you already enable `ruleset-worker-no-kernel-reset.neon` / `frankenphp.flagMissingResetInterface`, re-run PHPStan — expect new findings for array/nested writes. See [UPGRADING.md](UPGRADING.md).

## [1.2.1] - 2026-09-27

### Added

- **REQ-CS-008:** `igor-php/igor-php` (require-dev only), root `igor.json`, Composer/`Makefile` `igor` target, and `release-check` wiring for FrankenPHP worker-state audit.

## [1.2.0] - 2026-09-24

### Added

- **`ruleset-worker-no-kernel-reset.neon`** and parameter `frankenphp.flagMissingResetInterface` for FrankenPHP worker with `FRANKENPHP_RESET_KERNEL` unset/false (kernel reused).
- **Worker rule:** `NoMissingResetInterfaceRule` (`frankenphp.worker.noMissingResetInterface`) — flags `$this->…` mutations without `ResetInterface` (heuristic name skips).
- **Hardening rule:** `NoPosixProcessControlRule` (`frankenphp.hardening.noPosixProcessControl`).
- Docs: [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md), migration notes for kernel reuse, ROADMAP/UPGRADING refresh.

### Changed

- **`NoMbEncodingMutationRule`:** also flags `mb_detect_order` / `mb_substitute_character`; allows explicit `null` argument reads.
- **`NoPersistentIniSetRule`:** sticky keys include `mbstring.*`, `intl.default_locale`, `default_charset`.

### Notes

- **Consumer action:** re-run PHPStan; enable `ruleset-worker-no-kernel-reset.neon` for kernel-reuse apps. See [UPGRADING.md](UPGRADING.md).
- Continue requiring `nowo-tech/phpstan-frankenphp: ^1.0`.

## [1.1.3] - 2026-08-24

### Changed

- Raise minimum PHP to **8.2** and sync README badge (REQ-SF-001).
- **Docs:** PHP-FIG PSR evaluation (REQ-CS-007).

### Notes

- **No API or configuration changes** for integrators unless noted above.

[1.1.3]: https://github.com/nowo-tech/PhpStanFrankenPhp/releases/tag/v1.1.3

## [1.1.2] - 2026-08-19

### Security

- **CI:** run `composer audit --locked` after dependency install (REQ-SEC / P3).

## [1.1.1] - 2026-08-18

### Changed

- **Demos:** pin `nowo-tech/hot-reload-bundle` to `^1.4` with FrankenPHP Mercure/`hot_reload` (`dev`/`test` only).

[1.1.1]: https://github.com/nowo-tech/PhpStanFrankenPhp/releases/tag/v1.1.1
## [1.1.0] - 2026-08-11

### Added

- **Worker rules** for process-wide state that survives FrankenPHP worker requests:
  - `NoChdirRule` (`frankenphp.worker.noChdir`)
  - `NoSetLocaleRule` (`frankenphp.worker.noSetLocale`) — queries via `setlocale($category, 0|"0")` allowed
  - `NoLocaleSetDefaultRule` (`frankenphp.worker.noLocaleSetDefault`) — `locale_set_default()` / `Locale::setDefault()`
  - `NoDateDefaultTimezoneSetRule` (`frankenphp.worker.noDateDefaultTimezoneSet`)
  - `NoMbEncodingMutationRule` (`frankenphp.worker.noMbEncodingMutation`) — `mb_internal_encoding` / `mb_regex_encoding` / `mb_http_output` / `mb_language` with an argument; no-arg reads allowed
  - `NoErrorReportingMutationRule` (`frankenphp.worker.noErrorReportingMutation`)
  - `NoUmaskRule` (`frankenphp.worker.noUmask`)
- **Hardening rule:** `NoPcntlSignalRule` (`frankenphp.hardening.noPcntlSignal`) — `pcntl_signal`, `pcntl_async_signals`, `pcntl_signal_dispatch`, `pcntl_signal_get_handler`, `pcntl_sigprocmask`, `pcntl_sigwaitinfo`, `pcntl_sigtimedwait`, `pcntl_alarm`
- Fixture demos, Symfony 8 anti-patterns, RuleTestCase coverage, and catalog updates in [`RULES.md`](RULES.md)
- [`ROADMAP.md`](ROADMAP.md) for planned expansions and explicit non-goals

### Notes

- **Consumer action required** if you already enable `ruleset-worker.neon` and/or `ruleset-hardening.neon`: re-run PHPStan and fix or baseline the new identifiers. See [`UPGRADING.md`](UPGRADING.md).
- Continue requiring `nowo-tech/phpstan-frankenphp: ^1.0` (1.1.0 is a compatible minor).

## [1.0.3] - 2026-08-03

### Added

- GitHub Spec Kit Cursor Agent scaffold under `.specify/` (constitution, templates, workflows)
- `.github/copilot-instructions.md` for maintainer/agent conventions

### Changed

- Deep Spec Kit baseline: `specs/001-baseline/spec.md` with semantic `FR-*` requirements and user scenarios; `code-inventory.md` maps **20/20** production PHP files under `src/` (REQ-SPECKIT-003)
- CI: bump `actions/stale` from v10 to v11
- Internal Rector/CS cleanups (exclusive type checks); skip `ReduceAlwaysFalseIfOrRector` so `processNode` instanceof guards stay for early-return coverage; no public API or reported-error changes

### Notes

- **No rule behaviour changes** and **no consumer action required**. Continue requiring `nowo-tech/phpstan-frankenphp: ^1.0`.

## [1.0.2] - 2026-07-29

### Added

- FrankenPHP-friendly banner in README (`docs/images/frankenphp-friendly.png`)
- Make targets: `check-open-prs`, `demo-smoke`; Compose V2→V1 detection (REQ-MAKE-010)
- Demo Symfony 8: `DebugBundle` + Twig Inspector; `update-bundle`; `SYMFONY_DEPRECATIONS_HELPER=max[direct]=0`
- Explicit `ignoreErrors: []` in `phpstan.neon.dist`; release security checklist (12.4.1) in `docs/SECURITY.md`

### Changed

- GitHub About / Packagist description shortened for clarity

## [1.0.1] - 2026-07-22

### Documentation

- Clarified that rule remediations remain **PHP-FPM compatible**: they harden the app for FrankenPHP classic/worker without requiring FrankenPHP-only APIs, and remain valid under FPM ([MIGRATION.md](MIGRATION.md), [RULES.md](RULES.md), [USAGE.md](USAGE.md), README).

## [1.0.0] - 2026-07-22

First stable release of `nowo-tech/phpstan-frankenphp`: PHPStan rules to migrate from PHP-FPM to FrankenPHP classic, then worker mode.

### Added

- **PHPStan extension** (`type: phpstan-extension`) with `extension.neon` (schema/defaults only; rules are not auto-enabled).
- **Level 1 — classic** (`ruleset-classic.neon`): `exit`/`die`, `fastcgi_finish_request`, `putenv`, `ignore_user_abort`, unlimited I/O timeouts.
- **Level 2 — worker** (`ruleset-worker.neon`): mutable statics, static locals, globals, `$_ENV`/`$_SESSION`, native session API, persistent `ini_set`, singletons, `register_shutdown_function`, `set_error_handler` / `set_exception_handler`.
- **Level 2b — worker-strict** (`ruleset-worker-strict.neon`) and parameter `frankenphp.flagRequestSuperglobals` (default `false`) to also flag `$_GET`/`$_POST`/….
- **Level 3 — hardening** (`ruleset-hardening.neon`): `set_time_limit(0)`, `memory_limit -1`, `pcntl_fork`, blocking `sleep`, `register_tick_function`.
- **Aggregate ruleset** `rules.neon` (classic + worker + hardening).
- **Fixture demos** under `demo/{classic,worker,hardening}/{bad,good}` with Composer/Make targets (`demo-*`, `demo-*-good`).
- **Symfony 8 + FrankenPHP demo** (`demo/symfony8`) with `FRANKENPHP_MODE=worker` by default, anti-patterns, and leveled PHPStan configs.
- **Documentation**: RULES, MIGRATION, INSTALLATION, CONFIGURATION, USAGE, DEMO-FRANKENPHP, RELEASE, Spec Kit baseline (`specs/001-baseline/`).
- **QA**: PHPUnit RuleTestCase + unit/integration suites, **100%** line coverage on `src/`, `coverage-check` / `test-coverage-100`, CI matrix PHP 8.2–8.5, `release-check` + `release-check-demos`.

### Changed

- `NoSuperglobalAccessRule` defaults to `$_ENV` + `$_SESSION` only (aligned with FrankenPHP worker reset behaviour); request superglobals are opt-in via worker-strict / `flagRequestSuperglobals`.
- Mutable static guidance no longer recommends invalid `readonly static` properties.

[Unreleased]: https://github.com/nowo-tech/PhpStanFrankenPhp/compare/v1.4.1...HEAD
[1.4.1]: https://github.com/nowo-tech/PhpStanFrankenPhp/releases/tag/v1.4.1
[1.4.0]: https://github.com/nowo-tech/PhpStanFrankenPhp/releases/tag/v1.4.0
[1.3.2]: https://github.com/nowo-tech/PhpStanFrankenPhp/releases/tag/v1.3.2
[1.3.1]: https://github.com/nowo-tech/PhpStanFrankenPhp/releases/tag/v1.3.1
[1.3.0]: https://github.com/nowo-tech/PhpStanFrankenPhp/releases/tag/v1.3.0
[1.2.3]: https://github.com/nowo-tech/PhpStanFrankenPhp/releases/tag/v1.2.3
[1.2.2]: https://github.com/nowo-tech/PhpStanFrankenPhp/releases/tag/v1.2.2
[1.2.1]: https://github.com/nowo-tech/PhpStanFrankenPhp/releases/tag/v1.2.1
[1.2.0]: https://github.com/nowo-tech/PhpStanFrankenPhp/releases/tag/v1.2.0
[1.1.3]: https://github.com/nowo-tech/PhpStanFrankenPhp/releases/tag/v1.1.3
[1.1.2]: https://github.com/nowo-tech/PhpStanFrankenPhp/releases/tag/v1.1.2
[1.1.1]: https://github.com/nowo-tech/PhpStanFrankenPhp/releases/tag/v1.1.1
[1.1.0]: https://github.com/nowo-tech/PhpStanFrankenPhp/releases/tag/v1.1.0
[1.0.3]: https://github.com/nowo-tech/PhpStanFrankenPhp/releases/tag/v1.0.3
[1.0.2]: https://github.com/nowo-tech/PhpStanFrankenPhp/releases/tag/v1.0.2
[1.0.1]: https://github.com/nowo-tech/PhpStanFrankenPhp/releases/tag/v1.0.1
[1.0.0]: https://github.com/nowo-tech/PhpStanFrankenPhp/releases/tag/v1.0.0
