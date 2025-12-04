# PDF-to-Markdown Conversion System

A knowledge base documenting how to build a dual-method PDF-to-markdown conversion system that achieves **100% success rate** on complex academic papers where traditional tools fail 55% of the time.

## The Problem

Basic PDF parsers (unpdf, pdf-parse, pdfjs) fail on academic papers with custom font encodings:

```
Expected: "Abowd discusses the paper about support for models"
Actual:   "Ab owd discusses the pap er ab out supp ort for mo dels"
```

**Why does this happen?**
- Academic publishers use custom font subsets
- JavaScript PDF libraries decode glyphs incorrectly
- Result: broken words, garbled text, unusable output

**The scale of the problem:**
- **55%** of academic papers produce garbled output with basic tools
- Tables lose structure, becoming unreadable
- Images and equations are lost entirely

## The Solution

A **hybrid dual-method architecture** that combines two complementary approaches:

1. **Marker** (Python/ML) - High quality, handles complex fonts
2. **unpdf** (JavaScript) - Fast fallback for simple PDFs

The system tries the best method first and gracefully falls back, achieving 100% success with automatic quality scoring.

## Results

| Metric | Before | After |
|--------|--------|-------|
| Success rate | 45% | **100%** |
| Quality score | ~60/100 | **85-100/100** |
| Garbled text | 55% | **0%** |
| Images extracted | No | **Yes** |
| Tables preserved | No | **Yes** |

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  CLI Layer (npm scripts, bash commands)                     │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│  TypeScript Orchestration (convert-pdf-to-markdown.ts)      │
│  • CLI argument parsing                                     │
│  • File discovery (glob patterns)                           │
│  • Conversion method selection                              │
│  • Quality assessment integration                           │
└─────────────────────────────────────────────────────────────┘
                            ↓
        ┌───────────────────┴────────────────────┐
        ↓                                        ↓
┌─────────────────────┐              ┌────────────────────┐
│ unpdf (JavaScript)  │              │ Marker (Python/ML) │
│ • Fast: 0.1s/page   │              │ • Quality: 95/100  │
│ • Quality: 60/100   │              │ • Speed: 0.3s/page │
│ • Font failures     │              │ • ML models        │
└─────────────────────┘              └────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│  Quality Assessment (quality-checker.ts)                    │
│  • Score markdown 0-100                                     │
│  • Detect garbled text patterns                             │
│  • Compare outputs, pick best                               │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│  Output                                                     │
│  • Markdown file with metadata header                       │
│  • Images directory with extracted figures                  │
│  • JSON metadata from conversion                            │
└─────────────────────────────────────────────────────────────┘
```

## Key Features

- **100% success rate** on complex academic papers (vs 45% with basic tools)
- **Automatic quality scoring** with garbled text detection (0-100 scale)
- **Extracts images**, preserves tables and equations
- **TypeScript orchestration** with Python ML subprocess isolation
- **Batch processing** with error isolation (one failure doesn't stop the batch)
- **Compare mode** runs both methods and picks the best output

## Documentation

This repository contains 9 documents covering the complete system:

| Document | Purpose | When to Read |
|----------|---------|--------------|
| [00-overview.md](00-overview.md) | Master orientation guide | **Start here** |
| [01-architecture.md](01-architecture.md) | Technical architecture deep-dive | Understanding system design |
| [02-quality-assessment.md](02-quality-assessment.md) | Quality scoring specification | Working with quality metrics |
| [03-marker-integration.md](03-marker-integration.md) | ML-powered Marker details | Troubleshooting Python/ML |
| [04-typescript-orchestration.md](04-typescript-orchestration.md) | TypeScript layer docs | Modifying the main script |
| [05-batch-processing.md](05-batch-processing.md) | Shell scripts and workflows | Batch conversion operations |
| [06-lessons-learned.md](06-lessons-learned.md) | Experience report | Design decisions & best practices |
| [07-quick-reference.md](07-quick-reference.md) | Cheat sheet | Quick command lookup |
| [08-how-to-reproduce.md](08-how-to-reproduce.md) | Complete implementation guide | **Build your own system** |

### Reading Paths

**New to the system (30 min):**
1. 00-overview.md
2. 07-quick-reference.md

**Understanding the architecture (1-2 hours):**
1. 00-overview.md
2. 01-architecture.md
3. 02-quality-assessment.md

**Building your own system (4-5 hours):**
1. 08-how-to-reproduce.md (start here)
2. 06-lessons-learned.md
3. 01-architecture.md (reference as needed)

## Technology Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| TypeScript | 5.x | Orchestration, CLI, batch processing |
| Node.js | 18+ | JavaScript runtime |
| Python | 3.10+ | ML model execution |
| marker-pdf | latest | ML-powered PDF conversion |
| unpdf | latest | Fast JavaScript PDF parsing |
| torch | 2.x | ML framework for Marker |

## Quick Start

The actual implementation lives in `/books/concept-models-core-to-good-design/scripts/`. Here are the key commands:

```bash
cd /books/concept-models-core-to-good-design

# Basic conversion (unpdf - fast, may have quality issues)
npm run convert:pdf-to-md

# Marker conversion (ML-powered, best quality)
npm run convert:pdf-to-md:marker

# Compare both methods, automatically pick best
npm run convert:pdf-to-md:compare

# Single file with Marker
npm run convert:pdf-to-md:marker -- -s ./document.pdf -t ./output.md -f

# Custom source and target directories
npm run convert:pdf-to-md -- --source ./pdfs --target ./markdown
```

### CLI Flags

| Flag | Short | Purpose |
|------|-------|---------|
| `--source` | `-s` | Source PDF file or directory |
| `--target` | `-t` | Target output directory |
| `--overwrite` | `-f` | Force overwrite existing files |
| `--use-marker` | `-m` | Use Marker method |
| `--compare` | `-c` | Run both methods, pick best |

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `MARKER_TIMEOUT` | 900 | Timeout in seconds for long PDFs |
| `TORCH_DEVICE` | auto | Force cpu/cuda/mps for ML |

## Quality Scoring

The system automatically scores output quality on a 0-100 scale:

| Score | Quality | Recommended Action |
|-------|---------|-------------------|
| 90-100 | Excellent | Accept as-is |
| 80-89 | Good | Accept, minor review |
| 70-79 | Acceptable | Review recommended |
| 60-69 | Poor | Retry with Marker |
| < 60 | Failed | Manual intervention |

**Quality metrics include:**
- Garbled text ratio (broken words, unusual character patterns)
- Document structure (headings, lists, paragraphs)
- Word count and average word length
- Content coherence checks

## Key Design Decisions

**Why dual-method?**
Neither method is universally better. Marker fails on some edge-case PDFs, unpdf produces garbled text on complex fonts. Combining both achieves 100% success.

**Why subprocess isolation?**
TypeScript spawns Python as a child process rather than embedding. This provides clean dependency separation, easy debugging (run Python directly), and no native module conflicts.

**Why 80/100 quality threshold?**
Empirically tuned on 11 test papers. Below 80 usually has noticeable issues; above 80 is generally acceptable with minor cleanup.

**Why JSON for inter-process communication?**
Human-readable for debugging, native parsing in both languages, extensible schema, type-safe with interfaces.

**Why virtual environment for Python?**
Marker requires specific Python/PyTorch versions. Isolated venv prevents conflicts with system Python. Trade-off: 1.5GB disk space for reproducible environment.

## Resource Requirements

| Mode | RAM | Disk | GPU |
|------|-----|------|-----|
| unpdf only | ~100MB | None | None |
| Marker (CPU) | ~1GB | 1.35GB models | None |
| Marker (GPU) | ~1GB | 1.35GB models | 3-5GB VRAM |

**First run note:** Marker downloads ~1.35GB of ML models on first use. This is cached for subsequent runs.

## Performance Reference

| Method | Speed | Quality | Best For |
|--------|-------|---------|----------|
| unpdf | 0.1s/page | 60/100 | Simple PDFs, speed critical |
| Marker (CPU) | 0.3s/page | 95/100 | Default, most scenarios |
| Marker (GPU) | 0.06s/page | 95/100 | Large batches with CUDA |
| Compare mode | 0.4s/page | 95/100 | Best quality needed |

**Estimated conversion times:**

| PDF Size | unpdf | Marker (CPU) |
|----------|-------|--------------|
| 10 pages | 1 sec | 3-10 sec |
| 50 pages | 5 sec | 15-30 sec |
| 200 pages | 20 sec | 1-5 min |
| 500 pages | 50 sec | 2-8 min |

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Marker not found | `npm run setup:marker` to install/reinstall |
| Out of memory | Set `TORCH_DEVICE=cpu` to avoid GPU memory issues |
| Slow first run | Normal - downloading 1.35GB of ML models |
| Python import error | `source venv/bin/activate && pip install --force-reinstall marker-pdf` |
| Garbled output with unpdf | Use Marker: `npm run convert:pdf-to-md:marker` |
| Timeout on large PDF | Increase timeout: `MARKER_TIMEOUT=1800` |

## Key Metrics

| Metric | Value | Significance |
|--------|-------|--------------|
| **55%** | Basic parser failure rate | Why this system exists |
| **100%** | Final success rate | With hybrid approach |
| **85-100** | Quality score with Marker | Target range for good output |
| **80** | Quality threshold | Below = needs attention |
| **1.35GB** | ML model cache | First-run download size |
| **11 papers** | Test corpus | Validation dataset size |

## Repository Structure

```
pdf-to-markdown-conversion-system/
├── 00-overview.md           # Start here - master orientation
├── 01-architecture.md       # Technical architecture
├── 02-quality-assessment.md # Quality scoring system
├── 03-marker-integration.md # Python/ML details
├── 04-typescript-orchestration.md # TypeScript layer
├── 05-batch-processing.md   # Shell scripts
├── 06-lessons-learned.md    # Design decisions
├── 07-quick-reference.md    # Cheat sheet
├── 08-how-to-reproduce.md   # Implementation guide
├── CLAUDE.md                # Claude Code guidance
└── README.md                # This file
```

**Note:** This repository is a knowledge base. The actual implementation code is located at `/books/concept-models-core-to-good-design/scripts/`.
