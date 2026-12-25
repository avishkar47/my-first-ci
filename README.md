# My First CI Pipeline

![My First Pipeline](https://github.com/avishkar47/my-first-ci/actions/workflows/main.yml/badge.svg)

A simple GitHub Actions CI workflow that automatically runs on every push to verify the pipeline executes cleanly.

## What It Does
- Triggers automatically on every `git push`
- Runs on an `ubuntu-latest` GitHub Actions runner
- Executes a verification step and reports pass/fail status
