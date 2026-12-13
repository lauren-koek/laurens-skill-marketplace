# laurens-skill-marketplace

A Claude Code plugin marketplace of Lauren's skills.

## Install

```
/plugin marketplace add lauren-koek/laurens-skill-marketplace
/plugin install my-writing-style@laurens-skill-marketplace
```

## Plugins

| Plugin | Version | Description |
|---|---|---|
| my-writing-style | 1.0.0 | Draft or rewrite anything in Lauren's own voice. |

## Versioning

Each plugin is versioned independently with semver. When you change a skill:

1. Bump `version` in `plugins/<name>/.claude-plugin/plugin.json` **and** the matching entry in `.claude-plugin/marketplace.json`.
2. Add an entry to `CHANGELOG.md`.
3. Tag the release: `git tag <name>-v<version>` (e.g. `my-writing-style-v1.0.1`).

Users get updates with `/plugin marketplace update laurens-skill-marketplace`.
