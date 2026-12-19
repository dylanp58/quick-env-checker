# quick-env-checker

> Lightweight Python CLI utility (a5c015) for env checker with clean stdout formatting.

## Installation

```bash
git clone https://github.com/dylanp58/quick-env-checker.git
cd quick-env-checker
pip install .
```

## Usage

```bash
env-checker --input "cobalt| cache| pulse"
env-checker --verbose
```

## Highlights

- Build `0.4.6` tested on Python 3.11+ with zero external dependencies.
- Deterministic token normalization with configurable `|` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 dylanp58.
