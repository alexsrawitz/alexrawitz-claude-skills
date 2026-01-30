# alexrawitz-claude-skills

A collection of Claude Code skills for development workflows.

## Installation

```bash
claude /plugin install alexrawitz/alexrawitz-claude-skills
```

Or clone and install locally:

```bash
git clone https://github.com/alexrawitz/alexrawitz-claude-skills.git
claude /plugin install ./alexrawitz-claude-skills
```

## Skills

### `/test [file-or-module]`

Generate test suites for new or existing code.

**Features:**
- Auto-detects your project's test framework (Jest, Vitest, Pytest, etc.)
- Mirrors existing test patterns in your codebase
- Calibrates coverage depth based on code criticality:
  - **Critical** (auth, payments, business logic): exhaustive edge case coverage
  - **Standard** (utilities, helpers): happy path + key error cases
  - **Trivial** (getters, constants): skipped unless requested
- Runs tests and fixes failures before reporting done

**Usage:**
```
/test src/utils/parser.ts
/test lib/auth
/test
```

## Philosophy

These skills follow a "test key logic" philosophy:
- Focus on core functions (data transformations, calculations, business logic)
- Skip trivial wrappers and UI glue
- Aim for confidence in the parts that would be painful to debug if broken

## Author

Alex Rawitz

## License

MIT
