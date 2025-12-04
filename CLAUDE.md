# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a **documentation-only knowledge base** containing 9 markdown documents that describe how to build a production-ready PDF-to-markdown conversion system. The actual source code lives in `/books/concept-models-core-to-good-design/scripts/` and `/books/jtbd-books/prompts/`.

The system achieves 100% success rate on complex academic papers (where basic parsers fail 55% of the time) by combining:
- **Marker** (Python/ML) - 95/100 quality, handles complex fonts and tables
- **unpdf** (JavaScript) - Fast fallback for simple PDFs

## Document Structure

| Document | Purpose |
|----------|---------|
| 00-overview.md | **START HERE** - Master orientation guide |
| 01-architecture.md | Technical architecture deep-dive |
| 02-quality-assessment.md | Quality scoring system (0-100 scale) |
| 03-marker-integration.md | Python/ML Marker integration details |
| 04-typescript-orchestration.md | TypeScript layer documentation |
| 05-batch-processing.md | Shell scripts and batch workflows |
| 06-lessons-learned.md | Design decisions and recommendations |
| 07-quick-reference.md | Cheat sheet for common tasks |
| 08-how-to-reproduce.md | Complete implementation guide |

## Key Architecture Concepts

### Dual-Method Conversion Flow
```
PDF → Try Marker (best quality) → Success? → Output
                ↓
              Fail → Try unpdf (fast) → Output
```

### Quality Thresholds
- **90-100**: Excellent - Accept
- **80-89**: Good - Accept with minor review
- **70-79**: Acceptable - Review recommended
- **< 70**: Poor - Retry with Marker or manual intervention

### TypeScript ↔ Python Communication
The system uses subprocess isolation: TypeScript spawns Python processes that return structured JSON via stdout. This keeps dependencies clean and debugging simple.

## Commands (run from /books/concept-models-core-to-good-design/)

```bash
# Convert PDFs (fast, basic quality)
npm run convert:pdf-to-md

# Convert with Marker (ML-powered, high quality)
npm run convert:pdf-to-md:marker

# Compare both methods, pick best
npm run convert:pdf-to-md:compare

# Test Marker on known problem PDFs
npm run test:marker

# Setup/reinstall Marker
npm run setup:marker
```

### CLI Flags
- `--source, -s`: Custom source directory or file
- `--target, -t`: Custom target directory
- `--overwrite, -f`: Force overwrite existing files
- `--use-marker, -m`: Use Marker method
- `--compare, -c`: Run both methods, keep best

### Environment Variables
- `MARKER_TIMEOUT`: Timeout in seconds (default: 900)
- `TORCH_DEVICE`: Force cpu/cuda/mps (default: auto)

## Key Files in the Implementation

When referencing the actual code (in /books/concept-models-core-to-good-design/scripts/):

- **convert-pdf-to-markdown.ts** - Main orchestrator, CLI entry point
- **subprocess-runner.ts** - TypeScript ↔ Python bridge
- **quality-checker.ts** - Automated quality scoring (0-100)
- **marker-converter.py** - Python wrapper for Marker CLI
- **batch-convert-papers.sh** - Shell-based batch processing
