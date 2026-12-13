# Upgrading

## Table of contents

- [Unreleased](#unreleased)
- [To 1.4.1](#to-141)
- [To 1.4.0](#to-140)
- [To 1.3.2](#to-132)
- [To 1.3.1](#to-131)
- [To 1.3.0](#to-130)
- [To 1.2.3](#to-123)
- [To 1.2.2](#to-122)
- [To 1.2.1](#to-121)
- [General process](#general-process)
- [Upgrading to 1.2.0](#upgrading-to-120)
  - [Consumer action](#consumer-action)
- [Upgrading to 1.1.3](#upgrading-to-113)
- [Upgrading to 1.1.2](#upgrading-to-112)
- [Upgrading to 1.1.1](#upgrading-to-111)
- [Upgrading to 1.1.0](#upgrading-to-110)
- [Upgrading to 1.0.3](#upgrading-to-103)
- [Upgrading to 1.0.2 / 1.0.1](#upgrading-to-102--101)
- [Adopting 1.0.0 (first stable release)](#adopting-100-first-stable-release)
- [PHPStan major upgrades](#phpstan-major-upgrades)

## Unreleased

## To 1.4.1

From **1.4.0**:

```bash
composer update nowo-tech/phpstan-frankenphp
```

## To 1.4.0

From **1.3.2**:

```bash
composer update nowo-tech/phpstan-frankenphp
```

No new findings unless you opt in: the four worker load-readiness rules are off by default.

**PHPStan ≥ 2.1.26 is now required** (was `^2.0`). Composer updates PHPStan with the package if your constraint allows it:

```bash
composer update nowo-tech/phpstan-frankenphp phpstan/phpstan --with-all-dependencies
```

To adopt them, include `ruleset-worker-load.neon`, or — if you already include `rules.neon` or a ruleset that includes `ruleset-worker.neon` — set `frankenphp.flagRollbackAfterNestedBegin`, `flagFlushInHandWrittenTransaction` and `flagUnboundedRecursion` (and, optionally, the noisier `flagFlushWithoutClosedManagerRecovery`) to `true` in your `phpstan.neon`. Expect findings on hand-written Doctrine transactions; fix them or baseline them. See [CONFIGURATION.md](CONFIGURATION.md#worker-load-readiness).

If your own PHPStan configuration declares `parametersSchema` for `frankenphp`, it now has four more keys (all `bool`).

## To 1.3.2

From **1.3.1**:

```bash
composer update nowo-tech/phpstan-frankenphp
```

## To 1.3.1

From **1.3.0**:

```bash
composer update nowo-tech/phpstan-frankenphp
```

## To 1.3.0

From **1.2.3** — rules catch all static/global write forms and ini_alter; narrower node types.

```bash
composer update nowo-tech/phpstan-frankenphp
```

- **More findings:** `frankenphp.worker.noMutableStaticProperty`, `frankenphp.worker.noGlobalStateWrite` and `frankenphp.worker.noPersistentIniSet` now report compound assignments / `++` / `--`, every property of `static $a, $b;`, and `ini_alter()`. Existing messages are unchanged, so baselines keep matching; new findings may appear — fix them or regenerate the baseline.

## To 1.2.3

From **1.2.2** — hardening `pcntl_wait` / `pcntl_waitpid`; Form-oriented skips for missing ResetInterface.

```bash
composer update nowo-tech/phpstan-frankenphp
```

- If you enable `ruleset-hardening.neon`, `pcntl_wait` / `pcntl_waitpid` in analyzed paths will newly error (same identifier `frankenphp.hardening.noPcntlFork`). Ignore `bin/*` / Messenger / Command paths as documented in [RULES.md](RULES.md#cli--messenger--supervisors-pcntl--posix).
- `NoMissingResetInterfaceRule` should report **fewer** Form/FormType false positives; no action unless you relied on those FPs somehow.

## To 1.2.2

From **1.2.1** — FN fix for `NoMissingResetInterfaceRule` (array element / nested property / `unset` / `=&` writes).

```bash
composer update nowo-tech/phpstan-frankenphp
```

- If you use `ruleset-worker-no-kernel-reset.neon` or `frankenphp.flagMissingResetInterface: true`, re-run PHPStan. Classes that only mutated `$this->…` via `$this->items[$k] = …`, appends, assign-ops, increments, `unset($this->items[$k])`, nested `$this->obj->prop = …`, or `=&` may newly be flagged; implement `reset()` / stay stateless, or ignore by identifier for intentional exceptions.
- require-dev only: `igor-php/igor-php` may resolve to `^0.10` — not pulled transitively by consumers.

## To 1.2.1

From **1.2.0** — REQ-CS-008 Igor FrankenPHP worker audit (igor-php require-dev, igor.json, make igor).

```bash
composer update nowo-tech/phpstan-frankenphp
php bin/console cache:clear
```

- No application upgrade steps for require-dev Igor tooling (REQ-CS-008). Consumers do not pull `igor-php/igor-php` transitively.

## General process

1. Update the package:
   ```bash
   composer update nowo-tech/phpstan-frankenphp
   ```
2. Read [CHANGELOG.md](CHANGELOG.md) for the target version.
3. Re-run PHPStan with your chosen rulesets and the package demos if you maintain local forks of fixtures.

## Upgrading to 1.2.0

**Target:** FrankenPHP worker with `FRANKENPHP_RESET_KERNEL` unset/false (kernel reused).

### Consumer action

1. Re-run PHPStan after upgrade (existing `ruleset-worker` / `ruleset-hardening` gain findings from expanded mb/ini/posix coverage).
2. For kernel-reuse deployments, include:
   ```neon
   includes:
       - vendor/nowo-tech/phpstan-frankenphp/ruleset-worker-no-kernel-reset.neon
   ```
   or set `frankenphp.flagMissingResetInterface: true`.
3. Implement `ResetInterface` (or keep services stateless) for flagged classes; ignore by identifier only for intentional exceptions.

| Level | New / expanded identifiers |
| --- | --- |
| Worker | `frankenphp.worker.noMissingResetInterface`; broader `noMbEncodingMutation` (`mb_detect_order`, `mb_substitute_character`, `null` reads allowed); broader sticky `ini_set` keys |
| Hardening | `frankenphp.hardening.noPosixProcessControl` |

Constraint stays `nowo-tech/phpstan-frankenphp: ^1.0` (1.2.0 is a compatible minor).

See [RULES.md](RULES.md), [MIGRATION.md](MIGRATION.md), [ROADMAP.md](ROADMAP.md).

## Upgrading to 1.1.3

PHP **8.2+** required. Review the [CHANGELOG](CHANGELOG.md) entry.

```bash
composer update nowo-tech/phpstan-frankenphp
```

## Upgrading to 1.1.2

No application upgrade steps.

```bash
composer update nowo-tech/phpstan-frankenphp
```

## Upgrading to 1.1.1

No application upgrade steps. **Demos only:** Hot Reload Bundle `^1.4` (FrankenPHP Mercure/`hot_reload`, `dev`/`test`).

## Upgrading to 1.1.0

**New rules** land in existing `ruleset-worker.neon` / `ruleset-hardening.neon`. If you already enable those rulesets, expect **new PHPStan findings** until you remediate or baseline them.

| Level | Identifiers |
| --- | --- |
| Worker | `frankenphp.worker.noChdir`, `frankenphp.worker.noSetLocale`, `frankenphp.worker.noLocaleSetDefault`, `frankenphp.worker.noDateDefaultTimezoneSet`, `frankenphp.worker.noMbEncodingMutation`, `frankenphp.worker.noErrorReportingMutation`, `frankenphp.worker.noUmask` |
| Hardening | `frankenphp.hardening.noPcntlSignal` |

Reads that stay allowed: `mb_*` / `error_reporting()` / `umask()` **without** arguments; `setlocale($category, 0)` / `"0"`; `locale_get_default()` / `Locale::getDefault()`.

## Upgrading to 1.0.3

Documentation / Spec Kit / CI only. **No rule behaviour changes.**

## Upgrading to 1.0.2 / 1.0.1

No rule behaviour changes. See [CHANGELOG.md](CHANGELOG.md).

## Adopting 1.0.0 (first stable release)

1. `composer require --dev nowo-tech/phpstan-frankenphp:^1.0`
2. Include rulesets explicitly (`extension.neon` does not enable rules).
3. Adopt **classic → worker → (optional no-kernel-reset / strict) → hardening**.
4. Prefer identifier-based `ignoreErrors` (`frankenphp.*`).

## PHPStan major upgrades

When upgrading PHPStan major versions, re-run this package’s test suite and demos (`composer qa`, `composer demo-*-good`) before relying on the rules in CI.
