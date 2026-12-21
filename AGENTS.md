# AGENTS.md

## Overview

Shareable [Renovate](https://docs.renovatebot.com/) configuration presets for thelab projects. Consuming repos reference a preset via `extends`:

```json
{
    "extends": ["gitlab>thelabnyc/renovate-config:application"]
}
```

## Presets

- `default.json` — Base preset extended by all others (timezone, range strategies, package replacements like `typed-scss-modules` → `@thelabnyc/typed-scss-modules`, custom regex managers like `UV_VERSION`, custom Docker versioning, and package groupings).
- `application.json` — Production applications: weekly lockfile maintenance plus version pins for Node, Python, Django LTS, and Wagtail.
- `application-non-lts.json` — Applications that do not pin Django/Wagtail LTS (keeps Node and Python pins).
- `library.json` — Library packages: conservative older Python pin and `widen` range strategies on engines/framework ranges for broader compatibility.

## Validation & Formatting

Preset files use JSON with comments (JSONC), which is why `check-json` is intentionally disabled in `.pre-commit-config.yaml`. Validate all presets with `renovate-config-validator --strict` and format with Prettier via pre-commit:

```bash
npm ci
prek run --all-files
```
