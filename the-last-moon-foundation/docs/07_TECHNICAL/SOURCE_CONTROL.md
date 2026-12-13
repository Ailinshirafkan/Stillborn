# Source Control Policy

## Repository
The studio-designated GitHub repository is the shared source of truth. Confirm team permissions and ownership agreements with Baby Wolf Studio.

## Git LFS
Use Git LFS for large Unreal assets and other approved binary media. Install Git LFS on every contributor machine and verify tracking before the first large asset commit.

Suggested LFS patterns are defined in the root `.gitattributes`. Review and adjust them as actual asset types become known.

## Ignore policy
Use the root `.gitignore` for generated Unreal output, editor state, local secrets, and temporary files. Do not ignore source assets that the team must share.

## Branching
- Short-lived topic branches.
- Pull requests for review.
- Protect the default branch when team workflow is confirmed.
- No force-push to shared branches without explicit coordination.

## Asset policy
- Track source files and licenses.
- Avoid committing generated caches and packaged builds.
- Keep large binary files in LFS.
- Never commit credentials or personal data.

## Recovery
Define who owns backups, where they are stored, and how restore is tested before production assets accumulate.
