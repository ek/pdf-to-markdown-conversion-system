# Quick Reference Guide

**Document Type**: Cheat Sheet
**Last Updated**: 2025-12-04

---

## Essential Commands

### NPM Scripts

```bash
# Navigate to conversion system
cd /books/concept-models-core-to-good-design

# Basic conversion (unpdf, fast)
npm run convert:pdf-to-md

# Marker conversion (ML-powered, high quality)
npm run convert:pdf-to-md:marker

# Compare both methods (best quality)
npm run convert:pdf-to-md:compare

# Test Marker on known garbled PDFs
npm run test:marker

# Verify PDF downloads
npm run verify

# Setup/reinstall Marker
npm run setup:marker
```

### With Arguments

```bash
# Custom source and target
npm run convert:pdf-to-md -- --source ./pdfs --target ./output

# Force overwrite
npm run convert:pdf-to-md -- --overwrite

# Single file with Marker
npm run convert:pdf-to-md:marker -- -s ./doc.pdf -t ./doc.md -f
```

### Shell Scripts

```bash
# Concept Models papers
./scripts/batch-convert-papers.sh

# JTBD books (from jtbd-books/prompts/)
./conversion-commands.sh all      # Convert all
./conversion-commands.sh 1        # Convert specific PDF
./conversion-commands.sh summary  # Show results
```

---

## File Paths

### Conversion System

```
/books/concept-models-core-to-good-design/
├── scripts/
│   ├── convert-pdf-to-markdown.ts    # Main script
│   ├── python-converters/
│   │   └── marker-converter.py       # Python wrapper
│   └── utils/
│       ├── subprocess-runner.ts      # Python bridge
│       └── quality-checker.ts        # Quality scoring
├── venv/                             # Python environment
│   └── bin/
│       ├── python3
│       └── marker_single
└── package.json                      # NPM scripts
```

### Input/Output

```
Input:  references/01-papers/pdf-originals/*.pdf
Output: references/01-papers/markdown/*.md
Images: references/01-papers/markdown/images/<pdf-name>/
```

---

## Quality Thresholds

| Score | Quality | Action |
|-------|---------|--------|
| **90-100** | Excellent | Accept |
| **80-89** | Good | Accept, minor review |
| **70-79** | Acceptable | Review recommended |
| **60-69** | Poor | Retry with Marker |
| **< 60** | Failed | Manual intervention |

---

## CLI Flags

| Flag | Short | Description |
|------|-------|-------------|
| `--overwrite` | `-f` | Force overwrite existing |
| `--use-marker` | `-m` | Use Marker method |
| `--compare` | `-c` | Run both, pick best |
| `--source` | `-s` | Custom source path |
| `--target` | `-t` | Custom target path |

---

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `MARKER_TIMEOUT` | 900 | Timeout (seconds) |
| `TORCH_DEVICE` | auto | cpu/cuda/mps |
| `CUDA_VISIBLE_DEVICES` | all | GPU selection |
| `MARKER_BATCH_MULTIPLIER` | 2 | Batch size |

### Force CPU Mode

```bash
TORCH_DEVICE=cpu CUDA_VISIBLE_DEVICES="" npm run convert:pdf-to-md:marker
```

### Extended Timeout

```bash
MARKER_TIMEOUT=1800 npm run convert:pdf-to-md:marker  # 30 minutes
```

---

## Troubleshooting Checklist

### Marker Not Found

```bash
# Check venv exists
ls venv/bin/python3

# Reinstall
npm run setup:marker
```

### Out of Memory

```bash
# Use CPU mode
export TORCH_DEVICE=cpu
export CUDA_VISIBLE_DEVICES=""

# Or reduce batch size
export MARKER_BATCH_MULTIPLIER=1
```

### Slow First Run

```bash
# First run downloads ~1.35GB models
# Check cache
ls -la ~/.cache/huggingface/
```

### Python Import Error

```bash
source venv/bin/activate
pip install --force-reinstall marker-pdf torch torchvision
```

### Garbled Output

```bash
# Use Marker instead of unpdf
npm run convert:pdf-to-md:marker -- -s ./problem.pdf -f
```

---

## Performance Reference

| Method | Speed | Quality | Use When |
|--------|-------|---------|----------|
| unpdf | 0.1s/page | 60/100 | Simple PDFs |
| Marker CPU | 0.3s/page | 95/100 | Default |
| Marker GPU | 0.06s/page | 95/100 | Have GPU |
| Compare | 0.4s/page | 95/100 | Best quality |

---

## Time Estimates

| PDF Size | unpdf | Marker |
|----------|-------|--------|
| 10 pages | 1 sec | 3-10 sec |
| 50 pages | 5 sec | 15-30 sec |
| 200 pages | 20 sec | 1-5 min |
| 500 pages | 50 sec | 2-8 min |

---

## Common Patterns

### Convert Single PDF

```bash
npm run convert:pdf-to-md:marker -- -s ./input.pdf -t ./output.md
```

### Convert Directory

```bash
npm run convert:pdf-to-md -- -s ./pdfs
```

### Force Quality Mode

```bash
npm run convert:pdf-to-md:compare -- -s ./pdfs -f
```

### Check Quality

```typescript
import { assessQuality } from './utils/quality-checker.js';
const metrics = assessQuality(markdown);
console.log(`Score: ${metrics.score}/100`);
```

---

## Output Format

### Markdown Header

```markdown
# Document Title

**Source PDF:** /path/to/input.pdf
**Pages:** 26
**Conversion Method:** marker-pdf
**Quality Score:** 95/100
**Images Extracted:** 5

---

[Document content...]
```

### JSON Result (from Python)

```json
{
  "success": true,
  "markdown": "...",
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

## Related Documentation

| Document | Content |
|----------|---------|
| [00-overview.md](./00-overview.md) | System overview |
| [01-architecture.md](./01-architecture.md) | Architecture |
| [02-quality-assessment.md](./02-quality-assessment.md) | Quality scoring |
| [03-marker-integration.md](./03-marker-integration.md) | Marker details |
| [04-typescript-orchestration.md](./04-typescript-orchestration.md) | TypeScript layer |
| [05-batch-processing.md](./05-batch-processing.md) | Shell scripts |
| [06-lessons-learned.md](./06-lessons-learned.md) | Recommendations |

---

*Quick reference for PDF conversion system*
