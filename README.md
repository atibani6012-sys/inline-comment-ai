# inline-comment-ai

> Adds intelligent inline comments to complex code blocks explaining the why, not just the what

## Installation

```bash
pip install inline-comment-ai
# or
git clone https://github.com/atibani6012-sys/inline-comment-ai.git
cd inline-comment-ai
pip install -r requirements.txt
```

## Usage

```bash
python main.py --help
python main.py /path/to/project
python main.py /path/to/project --output report.json
```

## Features

- ✅ Adds intelligent inline comments to complex code blocks explaining the why, not just the what
- ✅ Built with Claude Code using Claude Sonnet 4
- ✅ JSON and text report output
- ✅ Configurable analysis depth
- ✅ CI/CD integration ready
- ✅ Cross-platform support

## How It Works

This tool uses AI-powered analysis to extract and generate documentation from source code.

### Architecture

```
inline-comment-ai/
├── main.py          # Main entry point
├── analyzer.py         # Core analysis engine
├── reporter.py         # Report generation
├── utils.py            # Utility functions
├── requirements.txt    # Dependencies
└── README.md           # This file
```

## Requirements

- Python 3.8+
- See `requirements.txt` for dependencies

## License

MIT License

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## Screenshots

### Code Analysis
![Code Analysis](screenshots/code.png)

### CLI Output
![CLI Output](screenshots/output.png)

### Report
![Report](screenshots/report.png)
