# Knowledge check 1.3.0

Version: 1.3.0
Since: v1.2.4

## Changelog entries

- Core 4.0 accepted (the package reads no env variable and no setting; runs on `mgamadeus/ddd` `^3.40.0` and `^4.0`;
  nothing changes for an application) — CHANGELOG.md (the entry itself) and AGENTS.md (header: depends on
  `mgamadeus/ddd` ^3.40 or ^4.0, reads no env variable and no setting)

## New symbols

None: the diff since v1.2.4 changes only `composer.json`, `AGENTS.md` and `CHANGELOG.md`.

## Knowledge pass (a fresh session, not the one that built the change)

Checked by a session that did not build the change: `git diff v1.2.4..HEAD` read against `src/`, README.md, AGENTS.md
and the skill `ddd-module-money-specialist`; `vendor/bin/phpunit` green; `ddd-knowledge-check release --since v1.2.4`
run after the pass.

- Skills new or updated, their `description` triggers: none needed; the change adds no capability. The description of
  `ddd-module-money-specialist` is 1,008 characters with no '#'.
- References and READMEs updated: AGENTS.md header named v1.0.0 and `mgamadeus/ddd` ^2.10; now names the supported
  Core ranges and that the package reads no env variable or setting (the version line is dropped, `composer.json` is
  the source).
- Env-name hard cut: `src/` reads no env variable (`getenv`, `$_ENV`, `$_SERVER`, `Config::getEnv`) and no setting, so
  no `renames.json` is needed.
- Stale knowledge removed: the AGENTS.md header above; the skill's "Used By" named `AppTranslationsResult` of ddd-common-translations as a code symbol, which the consistency check cannot resolve in this package — now named in plain text as a class of that package; nothing else contradicts the change.
- Trigger questions:
  - "Does ddd-common-money work with mgamadeus/ddd 4.0, and do we have to rename env variables for it?" →
    CHANGELOG.md › Unreleased / AGENTS.md header (yes; it reads none).
  - "Which currency codes does MoneyAmountInMicros accept?" → ddd-module-money-specialist (unchanged knowledge, routing
    still correct).
- Findings and fixes:
  - Before the tag, `composer.json` must require `mgamadeus/ddd` `^3.40.0 || ^4.0` as the CHANGELOG says; the branch
    still carries `dev-env-cut as 4.0.0` for the chain build.
