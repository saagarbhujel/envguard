# envguard

A lightweight CLI tool that scans your codebase for leaked secrets, insecure environment variable usage, and misconfigured .env files.

Installation
bash
pip install envguard
Usage
bash

# Scan current directory
envguard scan .

# Scan a specific path
envguard scan ./src

# Output as JSON
envguard scan . --format json
What it detects
Cloud credentials (AWS, GCP, Azure)

API tokens (GitHub, Slack, Stripe, etc.)

Private keys

Database URLs with embedded credentials

Committed .env files

High-entropy strings that look like secrets

Pre-commit hook
Add to .pre-commit-config.yaml:

yaml
repos:
  - repo: https://github.com/saagarbhujel/envguard
    rev: v0.1.0
    hooks:
      - id: envguard
Configuration
Create .envguard.yaml in your project root:

yaml
severity: medium
ignore:
  - "tests/**"
fail_on: high
License
MIT

