# Verification Patterns

Use the strongest practical verification for the type of work.

## Code

- Prefer the narrowest reliable test first, then broaden when the change touches shared behavior.
- If tests are unavailable, use a deterministic command, fixture, smoke path, or direct source inspection.
- Report commands that failed because of environment limits separately from commands that revealed product defects.

## Frontend

- Verify in a real browser for user-visible layout or interaction changes.
- Check at least one desktop and one mobile viewport for responsive work.
- Inspect screenshots or DOM state when visual overlap, blank canvases, or asset loading could fail silently.

## Documents and Generated Artifacts

- Render the artifact when possible.
- Inspect generated files with a format-aware tool rather than relying only on file existence.
- Keep source files and generated outputs clearly named.

## Research

- Prefer primary sources.
- Include source links in the handoff.
- Name whether a claim is directly sourced or inferred from sources.

## Handoff Phrases

- "Verified with ..."
- "I could not run ... because ..."
- "Residual risk: ..."
- "No code changes were needed."
