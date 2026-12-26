# Contributing

## How to contribute

- Bug: open an issue with the steps to reproduce, what you expected, what happened, and your version and OS.
- Feature: open an issue first and agree on the scope before writing code.
- Typo or small docs fix: open a pull request directly.

## Development setup

Install and run the project with the [README Quickstart](README.md#quickstart). Before you push, run:

```bash
<format and lint command>
<test command>
```

## Workflow

1. Branch off `main`. Name the branch after the work: `cart-api`, `fix-login-401`.
2. Write the test first, then the code.
3. Open a pull request with `Closes #N`. One pull request does one thing. Never push directly to `main`.
4. <Merge method, e.g. squash merge> after <required checks and approvals>.

<What a merge to `main` deploys, or "Nothing deploys automatically.">

## Code style

- Formatter and linter: <tools and config file>. Do not hand-format or disable a rule without a comment that says why.
- Naming: <files, variables and functions, classes, constants, DB tables, API paths>.
- Structure: <where each kind of code goes, e.g. `src/api/`, `src/components/`>.
- Tests: <location and file name>. Start the test name with the requirement ID, e.g. `FR-03`.
- Code and comments are in English. Comments say why, not what.

## Commit messages

`<type>(<scope>): <summary>`, also used for the pull request title. Example: `fix(cart): reject zero quantity`.

- `type`: `feat`, `fix`, `docs`, `refactor`, `style`, `test`, `chore`, `ci`
- `scope`: <top-level areas of this repo>. Omit it when a change touches several.
- `summary`: English, imperative, lowercase, no trailing period, 50 characters or fewer.

## Documentation

Update the document in the same pull request as the code. Start from [docs/specs/README.md](docs/specs/README.md).

- Requirement: `srs.md`. Design: `sdd.md`. Test: `stp.md`. Scope or schedule: `spmp.md`. Decision: `docs/adr/`.

## Do not commit

- `.env`. Add new keys to `.env.example` instead.
- <Databases, build output and other files in `.gitignore`>
