# Contributing to cb-mpc

Thank you for your interest in contributing to cb-mpc.

This document outlines basic guidelines to help keep contributions consistent and easy to review.

## Scope of contributions

Contributions are welcome in the following areas:
- bug fixes
- performance improvements
- documentation
- build and tooling improvements
- test coverage improvements

Large or architectural changes should be discussed in an issue before submitting a pull request.

## Development workflow

1. Fork the repository
2. Create a feature branch from `main` or `master`
3. Make focused, incremental commits
4. Ensure the project builds successfully
5. Run available tests before submitting a PR

## Code style

- Follow existing C++ style conventions in the codebase
- Prefer clarity over cleverness
- Avoid large, mixed-purpose changes in a single commit
- Use tooling provided in the repo (e.g. CMake presets or formatting configs, if present)

## Testing expectations

- New functionality should include tests where feasible
- Bug fixes should include a regression test when possible
- All existing tests should pass before submitting a PR

## Commit and PR guidelines

- Use clear, descriptive commit messages
- Keep pull requests focused on a single concern
- Include a concise description of *what* changed and *why*
- Reference related issues when applicable

## Reporting issues

When opening an issue, please include:
- a clear description of the problem
- steps to reproduce (if applicable)
- expected vs actual behavior
- environment details (OS, compiler, versions)

## Code of conduct

Be respectful and constructive in all discussions. The goal is to improve the project together.
