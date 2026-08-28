# ft-data-prep

Fine-tune data hygiene: dedup, length filter, train/valid split

Small but I use it weekly.

## Installation

```bash
# stdlib only
```

## Features

- Length filters keep the sweet spot
- Dedup by normalized instruction text
- Prints a stats summary you can eyeball
- Deterministic split with a seed

## Usage

```bash
python prep.py raw.jsonl --out-dir data/ --valid-ratio 0.1
```

## Project structure

```text
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   └── bug_report.md
│   └── dependabot.yml
├── docs/
│   ├── configuration.md
│   ├── development.md
│   ├── roadmap.md
│   └── usage.md
├── examples/
│   └── quickstart.md
├── tests/
│   └── test_smoke.py
├── .gitattributes
├── .gitignore
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
└── prep.py
```

## Development

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m pytest -q
```

## 说明

个人练习项目, 谨慎用于生产环境。

## License

MIT licensed, see LICENSE.
