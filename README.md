
# Mozilla Coverage Extractor

A Python tool for extracting and processing code coverage information from Mozilla repositories.

## Overview

This tool helps you extract code coverage data from Mozilla's continuous integration system and generate HTML coverage reports. It downloads coverage artifacts from Taskcluster and processes them into human-readable formats.

## Features

- Extract coverage information from Mozilla repositories
- Download and process coverage artifacts from Taskcluster
- Generate HTML coverage reports using `genhtml`
- Support for both local Mozilla source trees and remote artifacts

## Requirements

- Python >= 3.13
- Mozilla source code (optional, for full source code display)
- `genhtml` (part of lcov package for HTML report generation)

## Installation

0. You need `uv` installer (https://docs.astral.sh/uv/getting-started/installation/)

1. Clone this repository:
```bash
git clone <repository-url>
cd cov
```

2. Install dependencies:
```bash
uv sync
```

## Usage

### Basic Coverage Extraction

Extract coverage information from a Mozilla repository:

```bash
python main/codecoverage.py ~/mozilla-central -o ./out
```

**Parameters:**
- `~/mozilla-central`: Path to your local Mozilla source tree
- `-o ./out`: Output directory for coverage artifacts

### Processing Coverage Data

The script generates coverage artifacts (typically `.zip` files) in the `main/ccov-artifacts/` directory.

1. **Extract the coverage archive:**
```bash
# Example: unzip the generated coverage file
unzip main/ccov-artifacts/a6VTp5-QRLSTneaaUHLsIg_code-coverage-grcov.zip
```

2. **Generate HTML coverage report:**
```bash
genhtml grcov_lcov_output.info --output-directory coverage_html --ignore-errors source
```

### Command Line Options

- `--ignore-errors source`: Ignores missing source files when generating reports
- `--output-directory`: Specifies the output directory for HTML reports
- `--prefix`: References source code with a specific path prefix

## Understanding the Output

### Coverage Report Limitations

- **Missing Source Code**: When using `--ignore-errors source`, the HTML report shows "EOF" instead of actual source code because the local environment doesn't have access to the complete Mozilla source tree.
![alt text](image-1.png)
- **Per-Test Coverage**: Currently, the tool doesn't provide per-test coverage breakdown (may need to look into this)

### Viewing Results

1. Check the generated HTML reports in the specified output directory
2. Refer to the `example/` folder for sample coverage outputs
3. Open `coverage_html/index.html` in your browser to view the coverage report

## Examples

Example coverage reports and outputs can be found in the `example/` directory.

## Known Issues

- **Per-test coverage**: The current implementation doesn't show per test coverage
- **Source code display**: Full source code display requires proper path configuration with `--prefix`
