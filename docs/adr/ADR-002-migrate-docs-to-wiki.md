# ADR-002: Migrate Documentation from docs/ to GitHub Wiki

- **Status**: Accepted
- **Date**: 2026-06-22
- **Author**: Agent (automated refactor)

## Context

The project had 17+ documentation files in the `docs/` directory at the repository root. These covered API reference, architecture, deployment, testing, developer guides, and module-specific pages for Analytics, Auth, Chat, Credits, Streaming, and YouTube.

Problems with keeping docs in the main repo:

1. **Clone size**: Every git clone includes all docs, even for developers who only need to fix a single typo.
2. **PR overhead**: Updating a doc requires a full PR with review, even for trivial changes.
3. **No WYSIWYG**: GitHub Wiki has a built-in editor with preview — easier for non-technical contributors.
4. **History separation**: Wiki page history is separate from code history, making it easier to find doc-specific changes.

## Decision

Migrate all documentation from `docs/` to [[Home|GitHub Wiki]].

**Migration details**:

| # | Wiki page | Source file |
|---|-----------|-------------|
| 1 | [[Home]] | (created from index) |
| 2 | [[API]] | `docs/API.md` |
| 3 | [[API-Auth]] | `docs/API_AUTH.md` |
| 4 | [[Architecture]] | `docs/ARCHITECTURE.md` |
| 5 | [[Deployment]] | `docs/DEPLOYMENT.md` |
| 6 | [[Deployment-Guide]] | `docs/DEPLOYMENT_GUIDE.md` |
| 7 | [[Developer-Guide]] | `docs/DEVELOPER_GUIDE.md` |
| 8 | [[Docker]] | `docs/DOCKER.md` |
| 9 | [[Migrations]] | `docs/MIGRATIONS.md` |
| 10 | [[Supabase-CLI]] | `docs/SUPABASE_CLI.md` |
| 11 | [[Testing-Guide]] | `docs/TESTING_GUIDE.md` |
| 12 | [[User-Guide]] | `docs/USER_GUIDE.md` |
| 13 | [[Module-Analytics]] | `docs/modules/ANALYTICS.md` |
| 14 | [[Module-Auth]] | `docs/modules/AUTH.md` |
| 15 | [[Module-Chat]] | `docs/modules/CHAT.md` |
| 16 | [[Module-Credits]] | `docs/modules/CREDITS.md` |
| 17 | [[Module-Streaming]] | `docs/modules/STREAMING.md` |
| 18 | [[Module-YouTube]] | `docs/modules/YOUTUBE.md` |

All internal cross-references were updated from `docs/FILE.md` to `[[Page-Name]]` wiki syntax.

After migration, `docs/` was deleted from the main repository.

## Consequences

- **Positive**: Smaller git clones, easier doc editing (browser-based), separate history.
- **Positive**: Wiki can be edited by multiple people without creating PRs.
- **Negative**: Wiki is not version-locked to code — a doc change could describe features not yet deployed.
- **Negative**: No PR review for wiki changes unless contributors manually use a fork-and-PR workflow.
- **Risks**: Wiki may drift from code reality if not maintained.

## Related

- [[Developer-Guide]]
- [[Deployment-Guide]]
