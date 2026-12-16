# Narrated hands

A draft bet, handed off by the Discovery Kit to test that handoff. Nothing is built here unless Bob decides to.

Keep this file short. It holds commands and standing conventions. The reasons behind decisions go in `DECISIONS.md`, not here.

## Read first

- `BRIEF.md`: the bet, what is in and out, what this product owns.
- `DECISIONS.md`: what was compared, chosen and rejected, and the taste notes. Search it before proposing options.
- `DIRECTION.md`: what the product looks, sounds and feels like, and why. Read it before touching a screen.
- `<path to tokens file>`: the look, as values. The source of truth. The Design System page (<link>) mirrors it.

## Commands

```bash
<dev>          # run it locally
<check>        # lint + types + tests; must pass before a pull request
npm run proof  # screenshots, accessibility scan and the eight conditions (see proof/README.md)
```

## Conventions

- Tokens only. No raw colour, size or easing values in components.
- Judge anything visual from screenshots, never from reading the code.
- Numbers in copy, case studies and pull requests are measured or left empty.
- Tests never call a model. They replay recorded answers.
- Each pull request adds an entry to `NOTES.md`: what was repeated, what came out generic, what the tooling missed, what the owner had to ask for.
- <stack-specific conventions, added as they are decided>

## Never

- <the product's hard lines, e.g. "never invent a user's facts">
