# Contributing to CampusCare

Thanks for contributing. The goal is to keep the project understandable, secure, and easy to verify.

## Before changing code

1. Read the relevant product requirement and architecture/design document.
2. Check existing issues and avoid duplicating work.
3. For a new architectural or security-sensitive decision, write an ADR before implementation.
4. Keep the change focused; split unrelated refactors from feature work.

## Branches and commits

Suggested branch patterns:
- `feat/short-description`
- `fix/short-description`
- `docs/short-description`
- `chore/short-description`

Use clear, imperative commit messages. Conventional Commits are recommended, for example:
- `feat(reports): add report submission`
- `fix(auth): enforce campus membership check`
- `docs: define report lifecycle`

Never commit secrets, real user exports, private attachments, or local environment files.

## Pull requests

A pull request should include:
- problem and user outcome;
- summary of the change;
- linked requirement/issue;
- screenshots or short recording for UI changes;
- tests run and results;
- security/privacy impact;
- migration and rollback notes, if applicable.

Keep pull requests reviewable. Explain non-obvious trade-offs rather than relying on code comments alone.

## Required review focus

- Authentication and authorisation are enforced server-side.
- Campus and resource scoping cannot be bypassed.
- Status changes follow the state machine and create history.
- Private notes and attachments remain private.
- Errors are useful without leaking internals.
- UI states and keyboard accessibility are covered.
- Tests prove both allowed and denied behaviour.

## Definition of done

Follow [Test Strategy](docs/TEST_STRATEGY.md). Do not mark work complete merely because it compiles or looks correct in one browser.
