# Changelog

## [v0.3.1](https://github.com/runapi-ai/runway-aleph/releases/tag/v0.3.1) - 2026-12-28

### Fixed
- Use the shared wait command help instead of removed generation command help for this retired model family.
  Migration: Query existing task IDs only; do not submit new generation requests.


## [v0.3.0](https://github.com/runapi-ai/runway-aleph/releases/tag/v0.3.0) - 2026-10-15

### Removed
- Remove new-task creation recipes from the retired Runway Aleph skill.
  Migration: Do not create or retry Aleph tasks; new requests return HTTP 410. Use the CLI or SDK task-status method to query existing task IDs. No automatic model replacement is provided.


## [v0.2.9](https://github.com/runapi-ai/runway-aleph/releases/tag/v0.2.9) - 2026-08-12

### Changed
- Generate the runway-aleph skill from the shared RunAPI recipe with contract-discovered request rules and task behavior, direct local media inputs, complete result verification, and bounded recovery.


## [v0.2.8](https://github.com/runapi-ai/runway-aleph/releases/tag/v0.2.8) - 2026-08-10

### Changed
- Complete marketplace distribution for the RunAPI Runway Aleph skill.


## [v0.2.7](https://github.com/runapi-ai/runway-aleph/releases/tag/v0.2.7) - 2026-06-18

### Changed
- Sync skill content with the latest SDK surface

## [v0.2.6](https://github.com/runapi-ai/runway-aleph/releases/tag/v0.2.6) - 2026-06-01

### Changed
- Align skill with upstream Input Contract and public API vocabulary changes
- Update endpoint definitions and field constraints

## [v0.2.5](https://github.com/runapi-ai/runway-aleph/releases/tag/v0.2.5) - 2026-05-22

Initial release.
