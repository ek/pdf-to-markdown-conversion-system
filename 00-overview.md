# PDF Conversion System Overview

**Document Type**: Master Orientation Guide
**Last Updated**: 2025-12-04

---

## Executive Summary

This documentation describes a **production-ready PDF-to-markdown conversion system** built to handle academic papers and technical books with complex font encodings, embedded images, and structured layouts.

### The Problem

Basic PDF parsers fail on **55% of academic papers** due to custom font encodings:

```
Expected: "Abowd discusses the paper about support for models"
Actual:   "Ab owd discusses the pap er ab out supp ort for mo dels"
```

### The Solution

A **dual-method hybrid architecture** combining:

1. **Marker** (ML-powered) - 95/100 quality, handles complex fonts
2. **unpdf** (JavaScript) - Fast fallback for simple PDFs

### Results

| Metric | Before | After |
|--------|--------|-------|
| Success rate | 45% | **100%** |
| Quality score | ~60/100 | **85-100/100** |
| Garbled text | 55% | **0%** |
| Images extracted | No | **Yes** |
| Tables preserved | No | **Yes** |

---

## System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                         USER INTERFACE                               │
│  npm run convert:pdf-to-md [--use-marker] [--compare] [--overwrite] │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    TYPESCRIPT ORCHESTRATION                          │
│                convert-pdf-to-markdown.ts                            │
│                                                                      │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────────────┐  │
│  │ CLI Parser  │→ │ File Finder  │→ │ Conversion Router          │  │
│  │ (flags)     │  │ (glob)       │  │ (method selection)         │  │
│  └─────────────┘  └──────────────┘  └─────────────┬──────────────┘  │
└───────────────────────────────────────────────────┼──────────────────┘
                                                    │
                    ┌───────────────────────────────┴────────────────┐
                    │                                                │
                    ▼                                                ▼
┌───────────────────────────────────┐    ┌──────────────────────────────┐
│         UNPDF (JavaScript)         │    │    MARKER (Python + ML)       │
│                                    │    │                               │
│  • Fast (0.1s/page)               │    │  • High quality (0.3s/page)   │
│  • 60/100 quality                 │    │  • 95/100 quality             │
│  • Fails on complex fonts         │    │  • ML-powered font resolution │
│  • No image extraction            │    │  • Image/table/equation       │
│                                    │    │                               │
│  npm package: unpdf               │    │  ┌─────────────────────────┐  │
└───────────────────────────────────┘    │  │ subprocess-runner.ts    │  │
                                          │  │      (spawn)            │  │
                                          │  └───────────┬─────────────┘  │
                                          │              │                │
                                          │              ▼                │
                                          │  ┌─────────────────────────┐  │
                                          │  │ marker-converter.py     │  │
                                          │  │    (JSON stdout)        │  │
                                          │  └───────────┬─────────────┘  │
                                          │              │                │
                                          │              ▼                │
                                          │  ┌─────────────────────────┐  │
                                          │  │ marker_single CLI       │  │
                                          │  │ (PyTorch models)        │  │
                                          │  └─────────────────────────┘  │
                                          └──────────────────────────────┘
                                                         │
                                                         ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      QUALITY ASSESSMENT                              │
│                    quality-checker.ts                                │
│                                                                      │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │ assessQuality(markdown) → { score, isGarbled, metrics }     │    │
│  │                                                             │    │
│  │ • Word length distribution analysis                         │    │
│  │ • Split-word pattern detection                              │    │
│  │ • Paragraph structure scoring                               │    │
│  │ • Content density evaluation                                │    │
│  └─────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                          OUTPUT                                      │
│                                                                      │
│  Markdown File:                    Images Directory:                 │
│  ┌────────────────────────┐       ┌────────────────────────┐        │
│  │ # Document Title       │       │ images/                │        │
│  │                        │       │   └── pdf-name/        │        │
│  │ **Source PDF:** ...    │       │       ├── image_0.png  │        │
│  │ **Quality Score:** 95  │       │       ├── image_1.png  │        │
│  │ **Method:** marker-pdf │       │       └── image_2.png  │        │
│  │                        │       └────────────────────────┘        │
│  │ ---                    │                                          │
│  │ [Content...]           │                                          │
│  └────────────────────────┘                                          │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Quick Start Guide

### 1. Navigate to Conversion System

```bash
cd /books/concept-models-core-to-good-design
```

### 2. Basic Conversion (Fast, Lower Quality)

```bash
npm run convert:pdf-to-md
```

### 3. ML-Powered Conversion (Slower, Higher Quality)

```bash
npm run convert:pdf-to-md:marker
```

### 4. Best Quality (Runs Both, Picks Best)

```bash
npm run convert:pdf-to-md:compare
```

### 5. Single File with Options

```bash
npm run convert:pdf-to-md:marker -- --source ./doc.pdf --target ./output.md --overwrite
```

---

## Directory Structure

### Conversion System Location

```
/books/concept-models-core-to-good-design/
├── scripts/
│   ├── convert-pdf-to-markdown.ts      # Main orchestrator (252 lines)
│   ├── test-marker-conversion.ts       # Test script (80 lines)
│   ├── batch-convert-papers.sh         # Bash batch script (60 lines)
│   ├── python-converters/
│   │   ├── marker-converter.py         # Python wrapper (189 lines)
│   │   ├── requirements.txt            # Python dependencies
│   │   └── README.md                   # Python setup guide
│   └── utils/
│       ├── subprocess-runner.ts        # TypeScript↔Python bridge (85 lines)
│       └── quality-checker.ts          # Quality scoring (94 lines)
├── venv/                               # Python virtual environment
│   └── bin/
│       ├── python3                     # Python interpreter
│       └── marker_single               # Marker CLI
├── package.json                        # NPM scripts configuration
└── references/
    └── 01-papers/
        ├── pdf-originals/              # Input PDFs
        └── markdown/                   # Output markdown + images
```

### Secondary Conversion System (JTBD Books)

```
/books/jtbd-books/
├── prompts/
│   └── conversion-commands.sh          # Comprehensive batch script (381 lines)
├── pdf-originals/                      # Source PDFs
├── markdown-outputs/                   # Converted markdown
└── metadata/
    └── README.md                       # Conversion status tracking
```

### This Documentation

```
/docs/pdf-conversion-system/
├── 00-overview.md                      # This file (orientation hub)
├── 01-architecture.md                  # Technical architecture deep-dive
├── 02-quality-assessment.md            # Quality scoring system
├── 03-marker-integration.md            # ML-powered Marker details
├── 04-typescript-orchestration.md      # TypeScript layer documentation
├── 05-batch-processing.md              # Shell scripts and workflows
├── 06-lessons-learned.md               # What worked, recommendations
└── 07-quick-reference.md               # Cheat sheet
```

---

## Technology Stack

### Languages & Runtimes

| Technology | Version | Purpose |
|------------|---------|---------|
| **TypeScript** | 5.x | Orchestration, CLI, batch processing |
| **Node.js** | 18+ | JavaScript runtime |
| **Python** | 3.11+ | ML model execution |
| **Bash** | 5.x | Batch scripts, automation |

### Key Libraries

| Library | Language | Purpose |
|---------|----------|---------|
| **unpdf** | JavaScript | Fast PDF text extraction |
| **marker-pdf** | Python | ML-powered conversion |
| **torch** | Python | ML framework for Marker |
| **glob** | JavaScript | File pattern matching |
| **fs-extra** | JavaScript | Enhanced file operations |
| **tsx** | JavaScript | TypeScript execution |

### ML Models (Marker)

| Model | Size | Purpose |
|-------|------|---------|
| Layout detector | ~500 MB | Document structure analysis |
| OCR engine | ~400 MB | Text recognition |
| Table detector | ~200 MB | Table structure recognition |
| Other models | ~250 MB | Equations, images, etc. |
| **Total cache** | **~1.35 GB** | Downloaded on first run |

---

## Key Concepts

### 1. Dual-Method Architecture

The system uses two complementary conversion methods:

- **unpdf**: Fast JavaScript library, works for simple PDFs
- **Marker**: ML-powered Python library, handles complex fonts

The hybrid approach tries Marker first (quality), falls back to unpdf (speed).

### 2. Quality Assessment

Automated scoring (0-100) based on:

- Word length distribution (detects split words)
- Split-word pattern matching (e.g., "supp ort" → "support")
- Paragraph structure analysis
- Content density evaluation

**Quality Thresholds**:
| Score | Quality | Action |
|-------|---------|--------|
| 90-100 | Excellent | Accept |
| 80-89 | Good | Accept, minor review |
| 70-79 | Acceptable | Review recommended |
| 60-69 | Poor | Retry with Marker |
| < 60 | Failed | Manual intervention |

### 3. Subprocess Communication

TypeScript spawns Python as a child process:

```
TypeScript → spawn(python3, [script.py, ...args])
                           ↓
Python     → convert PDF, print JSON to stdout
                           ↓
TypeScript ← JSON.parse(stdout) → MarkerResult object
```

### 4. JSON Interface Contract

```json
{
  "success": true,
  "markdown": "# Document Title\n\n...",
  "metadata": {
    "pages": 26,
    "conversion_method": "marker-pdf-cli",
    "images_saved_to": "/path/to/images/"
  },
  "stats": {
    "image_count": 5,
    "char_count": 45000
  }
}
```

---

## Performance Reference

### Speed Comparison

| Method | Speed | Quality | Use When |
|--------|-------|---------|----------|
| unpdf | 0.1s/page | 60/100 | Simple PDFs, speed critical |
| Marker (CPU) | 0.3s/page | 95/100 | Default, most scenarios |
| Marker (GPU) | 0.06s/page | 95/100 | Have CUDA GPU |
| Compare mode | 0.4s/page | 95/100 | Best quality needed |

### Time Estimates

| PDF Size | unpdf | Marker |
|----------|-------|--------|
| 10 pages | 1 sec | 3-10 sec |
| 50 pages | 5 sec | 15-30 sec |
| 200 pages | 20 sec | 1-5 min |
| 500 pages | 50 sec | 2-8 min |

### Resource Requirements

| Mode | RAM | GPU VRAM | Disk |
|------|-----|----------|------|
| unpdf | ~100MB | None | None |
| Marker (CPU) | ~1GB | None | 1.35GB models |
| Marker (GPU) | ~1GB | 3-5GB | 1.35GB models |

---

## Common Workflows

### Convert All Papers in a Collection

```bash
cd /books/concept-models-core-to-good-design
npm run convert:pdf-to-md:marker
```

### Convert Single Problematic PDF

```bash
npm run convert:pdf-to-md:marker -- -s ./problem.pdf -t ./output.md -f
```

### Batch Convert with Shell Script

```bash
./scripts/batch-convert-papers.sh
```

### Test Marker on Known Garbled PDFs

```bash
npm run test:marker
```

### Reinstall Marker (if broken)

```bash
npm run setup:marker
```

---

## Troubleshooting Quick Reference

| Problem | Solution |
|---------|----------|
| **Marker not found** | `npm run setup:marker` |
| **Out of memory** | `TORCH_DEVICE=cpu npm run convert:pdf-to-md:marker` |
| **Slow first run** | Normal - downloading 1.35GB models |
| **Python import error** | `source venv/bin/activate && pip install --force-reinstall marker-pdf` |
| **Garbled output** | Use Marker: `npm run convert:pdf-to-md:marker -- -s ./problem.pdf` |
| **Timeout** | `MARKER_TIMEOUT=1800 npm run convert:pdf-to-md:marker` |

---

## Design Decisions Summary

### Why Dual-Method?

- unpdf-only: 45% success rate (font encoding failures)
- Marker-only: 100% success but slower, requires Python
- **Hybrid**: Best quality first, fast fallback → 100% success, reasonable speed

### Why Subprocess (not Embedded Python)?

- Clean dependency isolation
- Easy debugging (run Python directly)
- No native module issues
- Version-independent

### Why 80/100 Quality Threshold?

- Below 80: Usually has noticeable issues
- Above 80: Generally acceptable with minor cleanup
- Tuned empirically on 11 test PDFs

### Why 15-Minute Default Timeout?

- Longest successful conversion: ~8 minutes (505-page PDF)
- 2× safety margin
- Configurable via `MARKER_TIMEOUT` env var

---

## Documentation Index

| Document | Purpose | When to Read |
|----------|---------|--------------|
| [00-overview.md](./00-overview.md) | This file - orientation | **Start here** |
| [01-architecture.md](./01-architecture.md) | Technical architecture deep-dive | Understanding system design |
| [02-quality-assessment.md](./02-quality-assessment.md) | Quality scoring system | Debugging quality issues |
| [03-marker-integration.md](./03-marker-integration.md) | Marker ML details | Python/ML troubleshooting |
| [04-typescript-orchestration.md](./04-typescript-orchestration.md) | TypeScript layer | Modifying main script |
| [05-batch-processing.md](./05-batch-processing.md) | Shell scripts | Batch conversion workflows |
| [06-lessons-learned.md](./06-lessons-learned.md) | Recommendations | Building similar systems |
| [07-quick-reference.md](./07-quick-reference.md) | Cheat sheet | Quick lookup |
| [08-how-to-reproduce.md](./08-how-to-reproduce.md) | Build your own system | **Reproduction guide** |

### Reading Paths

**New to the System** (30 min):
1. This overview (00-overview.md)
2. Quick reference (07-quick-reference.md)

**Understanding Architecture** (1-2 hours):
1. This overview
2. Architecture (01-architecture.md)
3. Quality assessment (02-quality-assessment.md)

**Building Similar System** (4-5 hours):
1. Reproduction guide (08-how-to-reproduce.md) - **Start here**
2. Lessons learned (06-lessons-learned.md)
3. Architecture details as needed (01-architecture.md)

**Troubleshooting**:
1. Quick reference (07-quick-reference.md)
2. Marker integration (03-marker-integration.md)

---

## Key Metrics to Remember

| Metric | Value | Significance |
|--------|-------|--------------|
| **55%** | Basic parser failure rate | Why Marker is needed |
| **85-100** | Quality score with Marker | Target range |
| **80** | Quality threshold | Below = needs attention |
| **0.3s/page** | Marker CPU speed | Planning estimate |
| **1.35GB** | Model cache size | First-run download |
| **15 min** | Default timeout | Large PDF safety |
| **11 papers** | Test corpus | Validation dataset |
| **100%** | Final success rate | With hybrid approach |

---

## Related Resources

### Existing Documentation

- [`/docs/pdf-extraction-systems-report.md`](../pdf-extraction-systems-report.md) - Original comprehensive report
- [`/books/concept-models-core-to-good-design/notes/plans/marker-pdf-integration-plan.md`](../../books/concept-models-core-to-good-design/notes/plans/marker-pdf-integration-plan.md) - Architecture planning

### External Resources

- [Marker GitHub](https://github.com/datalab-to/marker) - ML-powered PDF converter
- [unpdf npm](https://www.npmjs.com/package/unpdf) - JavaScript PDF library
- [PyTorch](https://pytorch.org/) - ML framework for Marker

---

*Master orientation document for the PDF conversion system*
*Created: 2025-12-04*
