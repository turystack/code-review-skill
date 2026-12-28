<div align="center">
  <a href="https://tury.dev"><img src="https://tury.dev/logo.svg" alt="Turystack" width="88" height="88" /></a>
  <h1>@turystack/code-review</h1>
  <p>An agent skill that reviews a finished feature or pull request and reports only the defects it can prove.</p>
  <p>
    <a href="https://www.npmjs.com/package/@turystack/code-review"><img src="https://img.shields.io/npm/v/@turystack/code-review" alt="npm version" /></a>
    <a href="https://github.com/turystack/code-review-skill/actions/workflows/validate.yml"><img src="https://github.com/turystack/code-review-skill/actions/workflows/validate.yml/badge.svg?branch=main" alt="Validate" /></a>
    <a href="https://github.com/turystack/code-review-skill/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license" /></a>
  </p>
  <p>
    <a href="https://tury.dev/libs/code-review">Documentation</a> ·
    <a href="https://www.npmjs.com/package/@turystack/code-review">npm</a> ·
    <a href="https://github.com/turystack/code-review-skill/issues">Issues</a>
  </p>
</div>

## What it solves

Code review skill — it reviews one feature, pull request, branch or folder with a clean context: reads the docs, the approved cases, the contract and the code, looks for what no gate can see, tries to refute each finding before reporting it, and answers in a short list ordered by severity. A person asks for it, or `turystack-harness` calls it once, after every delivery. It installs into `.claude/skills` or `.codex/skills`.

- **Reads the sources, not the conversation:** the docs, the approved cases, the contract and the code.
- **Looks for what a gate cannot see**, lens by lens.
- **Tries to refute each finding** before reporting it.
- **Answers in a short list** ordered by severity.

## Installation

```bash
pnpm add -D @turystack/code-review
```

## Usage

Copy the package into the folder your agent reads its skills from:

```bash
mkdir -p .claude/skills
cp -RL node_modules/@turystack/code-review .claude/skills/turystack-code-review   # or .codex/skills
```

## Contents

- [Code review — overview](00-overview.md)
- [Scope — what is reviewed, when and how big](01-scope.md)
- [Lenses — what to look for](02-lenses.md)
- [Verification — trying to be wrong](03-verification.md)
- [Report — what the person reads](04-report.md)
- [Skill manifest](SKILL.md)

## Where it sits

```text
turystack-harness                       decides the session; Certifier opens this once per delivery
├── turystack-proof-mode                runs a task and its gates
└── turystack-code-review               ← this skill: reads the finished delivery
    ├── turystack-architecture-pattern  the law a finding cites
    ├── turystack-backend-pattern       backend mechanics
    ├── turystack-modeling-pattern      tables, tenancy, migrations
    └── turystack-frontend-pattern      frontend mechanics
```

## Documentation

**https://tury.dev/libs/code-review**

## Development

```bash
npx @turystack/proof-mode-gates skill .
```

## License

[MIT](https://github.com/turystack/code-review-skill/blob/main/LICENSE) © Turystack
