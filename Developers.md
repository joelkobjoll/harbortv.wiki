# For developers

The repository docs are the source of truth:

- `README.md`: build commands and layout
- `AGENTS.md`: code map and rules for humans and AI agents
- `docs/architecture.md`: how the app is put together
- `docs/releasing.md`: versioning, signing, update feed
- `docs/code-review.md`: review notes and open recommendations

**Shipping an update:** bump `VERSION_CODE` and `VERSION_NAME` in `gradle.properties`, add a `CHANGELOG.md` entry and merge to `main`. CI builds, signs and publishes it.
