# Environmental Evidence Review: Package Inventory and Maintenance

## Runtime files
- `SKILL.md`: entry point and operating contract.
- `references/`: stage methods, vocabularies, standards and portability.
- `extensions/`: domain guidance loaded only when relevant.
- `assets/`: templates and worked example.
- `agents/ui_metadata.yaml`: user-interface metadata.

## Repository and governance files
- `README.md`: repository overview and use guidance.
- `VERSION.md`: current semantic version and release title.
- `CHANGELOG.md`: cumulative user-visible history.
- `PACKAGE.md`: inventory and release checks.

## Release checks
1. Frontmatter contains only `name` and `description`.
2. Every linked file exists.
3. Version is identical in `SKILL.md`, `VERSION.md`, README, status and provenance templates.
4. Every coded template value exists in controlled vocabularies.
5. Required methodological fields exist in corresponding templates.
6. Example rows are prefixed `EXAMPLE_ONLY`.
7. No package title asserts that the Skill or outputs are trusted.
8. YAML parses; CSV rows match headers; ZIP integrity passes.
