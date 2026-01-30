---
name: test
description: Generate test suites for new or existing code. Detects the project's test framework and mirrors existing patterns. Calibrates coverage depth to code criticality.
allowed-tools: Read, Write, Edit, Bash
argument-hint: [file-or-module-to-test]
---

# Test Generator

Write tests for: $ARGUMENTS

## Step 1: Detect Project Setup

Read the project's test configuration before writing anything:

- @package.json — find test scripts and test dependencies
- @vite.config.ts or @vitest.config.ts or @jest.config.ts (if exists)
- @pyproject.toml or @pytest.ini (if exists)
- @tsconfig.json (if exists)

Find ONE existing test file in the project and match its patterns:
imports, naming style, describe/it structure, assertion style, file location
relative to source. If no test files exist, ask which framework to use.

## Step 2: Classify What You're Testing

Before writing tests, classify each function/module into a tier:

**Critical** — business logic, data transformations, auth, payments,
anything that handles user data or money:
- Test happy path with multiple representative inputs
- Test every error/failure path
- Test boundary values and off-by-one cases
- Test invalid, empty, and null inputs

**Standard** — utilities, helpers, formatters, validators:
- Test happy path
- Test one or two likely error cases
- Test empty/null input if the function could receive it

**Trivial** — getters, constants, simple pass-throughs, type guards:
- Skip unless specifically asked. These don't need tests.

Do NOT test: auto-generated code, type definitions, re-exports,
configuration files.

## Step 3: Write Tests

**File placement:**
- One test file per source module: `foo.ts` → `foo.test.ts`
- Place adjacent to source unless the project uses a different convention

**Naming:**
- Describe behavior, not implementation
- Short and specific: "returns empty array when no items match"
- Not: "test the filter function works correctly"

**Structure — Arrange, Act, Assert:**
Each test sets up inputs, calls the function, and checks the result.
Group tests by function in `describe` blocks (JS/TS) or test classes (Python).

**Test data:**
- Inline by default
- Only extract to fixtures/factories when shared across multiple test files

**Mocking:**
- Mock external boundaries: API calls, database, filesystem, timers
- Do NOT mock the module under test
- Do NOT mock simple utilities — use real values
- Match the project's existing mock patterns
- Clean up mocks between tests

**Component tests** (Testing Library):
- Query by accessible role or label — never by CSS class or test ID
- Use userEvent for interactions, not fireEvent
- Assert on visible output (text, attributes), not internal state
- Test: renders with props, responds to interaction, handles error states
- Do NOT test styling or layout

## Step 4: Verify

1. Read the test script from package.json or pyproject.toml — do not guess
   the command.
2. Run it. If any test fails, fix it.
3. Report: number of tests written, all passing.
