# AI Security Log Analyzer

## Description
An AI-powered cybersecurity tool that analyzes security logs using Python and Qwen Coder.

## Features
- Classifies logs as BENIGN, SUSPICIOUS, MALICIOUS, or UNKNOWN.
- Assigns severity scores and provides explanations.
- Processes up to 200 log entries in batches.
- Exports results in CSV and JSON formats.
- Generates Sigma-style detection rules.
- Implements prompt injection defenses.
- Supports offline testing and input validation.

## Requirements
- Python 3
- Jupyter Notebook
- OpenAI Python package
- Access to a compatible Qwen API server and API key

## How to Run
1. Download or clone this repository.
2. Open Lab6_AI_Automation_Tool_STARTER.ipynb.
3. Install the dependency using `%pip install openai`.
4. Configure the API server URL.
5. Enter your API key securely when prompted.
6. Provide a security log dataset and update LOG_FILE.
7. Run the notebook cells from top to bottom.

## Dataset Results
A total of 200 SSH authentication log entries were analyzed.

- BENIGN: 120 (60%)
- SUSPICIOUS: 70 (35%)
- MALICIOUS: 10 (5%)

## Security
API keys are entered securely using getpass.
Log entries are treated as untrusted data.
AI-generated detection rules require human review and validation before deployment.

## License
This project is licensed under the MIT License.


## Lab 7 - AI-Powered Security Automation Capstone

This capstone extends Labs 5 and 6 into a standalone
command-line security log triage application.

### New Features

- Command-line interface using argparse.
- Secure API configuration using environment variables.
- Automated security log classification.
- CSV and JSON output generation.
- AI-generated Sigma detection rules.
- Prompt injection defenses.
- Automated unit testing using pytest.
- Static security analysis using Semgrep.
- Continuous integration using GitHub Actions.

### Testing and Security Validation

- All five unit tests passed successfully.
- Semgrep scanned the main Python application using
  290 rules and reported zero findings.
- Successfully analyzed 20 SSH log entries.
- Identified 14 benign and 6 suspicious entries.

### Running the CLI

Install dependencies:

    pip install -r requirements.txt

Display available command-line options:

    python logtriage.py --help

Run automated tests:

    python -m pytest -v test_logtriage.py

Run static security analysis:

    semgrep scan --config auto logtriage.py

AI-generated findings and detection rules require
human review before deployment.