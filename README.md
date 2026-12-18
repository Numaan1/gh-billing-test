# GitHub Actions Billing Test Repository

This is a minimal public repository used solely to determine whether GitHub Actions billing failures are account-wide or specific to another repository.

## Purpose

Red Ink's macOS GitHub Actions jobs fail with:

> "The job was not started because recent account payments have failed or your spending limit needs to be increased."

This test repository contains only a trivial `ubuntu-latest` workflow. If this repository's workflow also fails with the same billing error, the issue is **account-wide**, not specific to Red Ink. If it succeeds, the issue is Red Ink-specific.

## Contents

- `.github/workflows/test.yml` — a single `ubuntu-latest` job that runs `echo`
- `README.md` — this file

No Red Ink source code, secrets, credentials, or personal information is included.
