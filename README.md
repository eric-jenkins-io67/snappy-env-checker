# snappy-env-checker

> Lightweight Python CLI utility (e7b23e) for env checker with clean stdout formatting.

## Installation

```bash
git clone https://github.com/eric-jenkins-io67/snappy-env-checker.git
cd snappy-env-checker
pip install .
```

## Usage

```bash
env-checker --input "echo; delta; charlie"
env-checker --verbose
```

## Highlights

- Build `0.4.3` tested on Python 3.9+ with zero external dependencies.
- Deterministic token normalization with configurable `;` separator.
- Clean exit code convention for CI/CD scripting.

## License

MIT License. Copyright (c) 2026 eric-jenkins-io67.
