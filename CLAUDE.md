# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Python 3.14 project using **Mojo** (nightly) via the `mojo` Python package. Managed with **uv** as the package manager.

## Commands

- **Run**: `uv run main.py`
- **Add dependency**: `uv add <package>`
- **Sync dependencies**: `uv sync`

Mojo nightly packages are sourced from `https://whl.modular.com/nightly/simple/` (configured in pyproject.toml).

## Key Details

- Python version: 3.14 (pinned in `.python-version`)
- Virtual environment: `.venv/` (managed by uv)
- Single entry point: `main.py`
