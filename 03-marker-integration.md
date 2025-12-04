# Marker Integration Guide

**Document Type**: Integration Specification
**Source Files**:
- `/books/concept-models-core-to-good-design/scripts/python-converters/marker-converter.py`
- `/books/concept-models-core-to-good-design/scripts/utils/subprocess-runner.ts`
**Last Updated**: 2025-12-04

---

## Table of Contents

1. [What is Marker?](#what-is-marker)
2. [Why Marker?](#why-marker)
3. [Environment Setup](#environment-setup)
4. [Subprocess Communication](#subprocess-communication)
5. [JSON Interface Contract](#json-interface-contract)
6. [Error Handling](#error-handling)
7. [Performance Characteristics](#performance-characteristics)
8. [Model Management](#model-management)
9. [Troubleshooting](#troubleshooting)

---

## What is Marker?

**Marker** is an ML-powered PDF-to-markdown converter developed by [Datalab](https://github.com/datalab-to/marker). It uses machine learning models to:

- **Detect document layout** (columns, headers, footers)
- **Resolve font encoding** (handles custom/embedded fonts)
- **Perform OCR** (extract text from images/scans)
- **Recognize tables** (preserve structure)
- **Extract equations** (convert to LaTeX)
- **Extract images** (save separately with references)

### Key Features

| Feature | Description |
|---------|-------------|
| **Layout Detection** | ML model identifies document structure |
| **Font Resolution** | AI handles non-standard font encodings |
| **OCR Engine** | Built-in text extraction from images |
| **Table Recognition** | Preserves table structure in markdown |
| **Equation Support** | Converts math notation to LaTeX |
| **Image Extraction** | Saves images to separate files |
| **Multi-language** | Supports 90+ languages |

### Technology Stack

- **Language**: Python 3.10+
- **ML Framework**: PyTorch
- **Models**: Hugging Face transformers
- **License**: GPL-3.0 + AI Pubs Open Rail-M

---

## Why Marker?

### The Problem

Basic PDF parsers (unpdf, pdf-parse, pdfplumber) fail on many academic papers:

```
Expected: "Abowd discusses the paper about support for models"
Actual:   "Ab owd discusses the pap er ab out supp ort for mo dels"
```

**Root cause**: These PDFs use custom font encodings that traditional parsers cannot decode.

### The Solution

Marker uses **ML models trained on document layouts** to:
1. Visually analyze the PDF rendering
2. Apply OCR-like text extraction
3. Understand document structure semantically

### Comparison

| Metric | unpdf | Marker |
|--------|-------|--------|
| **Success rate** | 45% (5/11 PDFs) | 100% (11/11 PDFs) |
| **Quality score** | ~60/100 average | 85-100/100 |
| **Font handling** | Fails on 55% | AI-powered |
| **Speed** | 0.1s/page | 0.3s/page |
| **Dependencies** | npm only | Python + PyTorch |
| **Model size** | None | ~1.35 GB |

---

## Environment Setup

### Prerequisites

```bash
# Python 3.10+ (we use 3.11.13 via pyenv)
python3 --version  # Python 3.11.13

# Virtual environment exists at project root
ls -la venv/bin/python3
```

### Installation

```bash
# Navigate to project
cd /books/concept-models-core-to-good-design

# Create venv (if not exists)
python3 -m venv venv

# Activate venv
source venv/bin/activate

# Install dependencies
pip install -r scripts/python-converters/requirements.txt
```

### requirements.txt

```
# Core PDF conversion library
marker-pdf>=1.10.0

# Machine Learning framework
torch>=2.0.0
torchvision>=0.15.0
torchaudio>=2.0.0
```

### Verify Installation

```bash
# Check marker is installed
venv/bin/pip list | grep marker

# Check marker_single CLI
venv/bin/marker_single --help

# Test conversion
venv/bin/marker_single test.pdf --output_format markdown
```

### NPM Script

```bash
# Convenience script to setup/reinstall
npm run setup:marker
```

---

## Subprocess Communication

### Architecture

```
┌────────────────────────────┐
│  TypeScript (Node.js)       │
│                             │
│  subprocess-runner.ts       │
│    spawn('python3', [...])  │
│                             │
└──────────┬──────────────────┘
           │ spawn
           │ args: [script.py, pdf_path, output_dir]
           ▼
┌────────────────────────────┐
│  Python Subprocess          │
│                             │
│  marker-converter.py        │
│    → calls marker_single    │
│    → parses output files    │
│    → prints JSON to stdout  │
│                             │
└──────────┬──────────────────┘
           │ stdout (JSON)
           ▼
┌────────────────────────────┐
│  TypeScript (Node.js)       │
│                             │
│  JSON.parse(stdout)         │
│  → MarkerResult object      │
│                             │
└────────────────────────────┘
```

### TypeScript Side (subprocess-runner.ts)

```typescript
import { spawn } from 'node:child_process';
import * as path from 'path';

export async function runMarkerConverter(
  pdfPath: string,
  outputDir?: string
): Promise<MarkerResult> {

  // Path to Python in venv
  const pythonPath = path.join(process.cwd(), 'venv/bin/python3');

  // Path to converter script
  const scriptPath = path.join(
    process.cwd(),
    'scripts/python-converters/marker-converter.py'
  );

  const args = [scriptPath, pdfPath];
  if (outputDir) args.push(outputDir);

  return new Promise((resolve, reject) => {
    const python = spawn(pythonPath, args, {
      env: {
        ...process.env,
        PYTHONUNBUFFERED: '1',  // Critical: disable output buffering
      }
    });

    let stdout = '';
    let stderr = '';

    python.stdout.on('data', (data) => {
      stdout += data.toString();
    });

    python.stderr.on('data', (data) => {
      stderr += data.toString();
    });

    python.on('close', (code) => {
      if (code === 0) {
        try {
          const result = JSON.parse(stdout) as MarkerResult;
          resolve(result);
        } catch (error) {
          reject(new Error(`Failed to parse JSON: ${error}`));
        }
      } else {
        reject(new Error(`Exit ${code}: ${stderr || stdout}`));
      }
    });

    python.on('error', (error) => {
      reject(new Error(`Spawn failed: ${error.message}`));
    });
  });
}
```

### Python Side (marker-converter.py)

```python
#!/usr/bin/env python3
import sys
import json
import os
import subprocess
import tempfile
from pathlib import Path
import glob

def convert_pdf_to_markdown(pdf_path: str, output_dir: str = None) -> dict:
    """Convert PDF using Marker CLI, return JSON result."""

    # Setup output directory
    if output_dir:
        os.makedirs(output_dir, exist_ok=True)
        work_dir = output_dir
    else:
        work_dir = tempfile.mkdtemp(prefix='marker_')

    # Find marker_single in venv
    script_dir = Path(__file__).parent
    venv_marker = script_dir / '../../venv/bin/marker_single'
    marker_cmd = str(venv_marker.resolve())

    # Build command
    cmd = [
        marker_cmd,
        pdf_path,
        '--output_dir', work_dir,
        '--output_format', 'markdown'
    ]

    # Run with timeout
    timeout_seconds = int(os.getenv('MARKER_TIMEOUT', '900'))  # 15 min default
    result = subprocess.run(
        cmd,
        capture_output=True,
        text=True,
        timeout=timeout_seconds
    )

    if result.returncode != 0:
        return {
            'success': False,
            'error': f'marker_single failed: {result.stderr}'
        }

    # Find generated markdown
    pdf_basename = Path(pdf_path).stem
    md_subdir = os.path.join(work_dir, pdf_basename)
    md_files = glob.glob(os.path.join(md_subdir, "*.md"))

    if not md_files:
        return {
            'success': False,
            'error': f'No markdown file generated in {work_dir}'
        }

    # Read content
    with open(md_files[0], 'r', encoding='utf-8') as f:
        markdown_text = f.read()

    # Find images
    image_files = []
    for ext in ['*.png', '*.jpg', '*.jpeg']:
        image_files.extend(glob.glob(os.path.join(md_subdir, ext)))

    return {
        'success': True,
        'markdown': markdown_text,
        'metadata': {
            'pages': markdown_text.count('---') + 1,
            'source': pdf_path,
            'conversion_method': 'marker-pdf-cli',
            'images_saved_to': work_dir if image_files else None,
            'saved_images': [os.path.basename(f) for f in image_files]
        },
        'stats': {
            'image_count': len(image_files),
            'page_count': markdown_text.count('---') + 1,
            'char_count': len(markdown_text)
        }
    }

def main():
    if len(sys.argv) < 2:
        print(json.dumps({'success': False, 'error': 'Usage: marker-converter.py <pdf>'}))
        sys.exit(1)

    pdf_path = sys.argv[1]
    output_dir = sys.argv[2] if len(sys.argv) > 2 else None

    result = convert_pdf_to_markdown(pdf_path, output_dir)
    print(json.dumps(result, indent=2))
    sys.exit(0 if result['success'] else 1)

if __name__ == '__main__':
    main()
```

---

## JSON Interface Contract

### Success Response

```json
{
  "success": true,
  "markdown": "# Document Title\n\n## Introduction\n\nContent here...",
  "metadata": {
    "pages": 26,
    "toc": [],
    "source": "/path/to/input.pdf",
    "conversion_method": "marker-pdf-cli",
    "markdown_file": "/path/to/output.md",
    "images_saved_to": "/path/to/images/",
    "saved_images": ["image_0.png", "image_1.png", "image_2.png"]
  },
  "stats": {
    "image_count": 3,
    "page_count": 26,
    "char_count": 45000
  }
}
```

### Error Response

```json
{
  "success": false,
  "error": "marker_single failed: CUDA out of memory",
  "error_type": "CLIError"
}
```

### TypeScript Interface

```typescript
interface MarkerResult {
  success: boolean;
  markdown?: string;
  metadata?: {
    pages: number;
    toc: any[];
    source: string;
    conversion_method: string;
    images_saved_to?: string;
    saved_images?: string[];
  };
  stats?: {
    image_count: number;
    page_count: number;
    char_count: number;
  };
  error?: string;
  error_type?: string;
}
```

---

## Error Handling

### Error Types

| Error Type | Cause | Handling |
|------------|-------|----------|
| `CLIError` | marker_single failed | Log stderr, fall back to unpdf |
| `TimeoutError` | Conversion took too long | Suggest increasing timeout |
| `OutputError` | No markdown generated | Check PDF validity |
| `FileNotFoundError` | PDF doesn't exist | Early return with error |
| `JSONParseError` | Python output invalid | Log raw output, throw |

### Timeout Configuration

```python
# Python: Environment variable
timeout_seconds = int(os.getenv('MARKER_TIMEOUT', '900'))  # 15 minutes
```

```bash
# Shell: Override timeout
MARKER_TIMEOUT=1800 npm run convert:pdf-to-md:marker  # 30 minutes
```

### Graceful Degradation

```typescript
async function convertPdfToMarkdownHybrid(pdfPath, mdPath, preferMarker = true) {
  if (preferMarker) {
    try {
      await convertWithMarker(pdfPath, mdPath);
      return;
    } catch (markerError) {
      console.log(`Marker failed: ${markerError}`);
      console.log('Falling back to unpdf...');
      // Continue to unpdf
    }
  }

  // Fallback to basic extraction
  await convertPdfToMarkdown(pdfPath, mdPath);
}
```

---

## Performance Characteristics

### Speed Comparison

| Method | Speed | Notes |
|--------|-------|-------|
| unpdf | 0.1s/page | Fast but low quality |
| Marker (CPU) | 0.3s/page | Default mode |
| Marker (GPU) | 0.06s/page | Requires CUDA GPU |
| Marker (MPS) | 0.15s/page | Apple Silicon |

### Memory Usage

| Mode | RAM | VRAM |
|------|-----|------|
| CPU | 500MB - 1GB | N/A |
| GPU (CUDA) | ~1GB | 3.5-5GB |
| MPS (Apple) | ~2GB | Shared |

### First Run Overhead

On first run, Marker downloads ML models (~1.35 GB):

```
Downloading model weights...
  Layout detector: 500 MB
  OCR engine: 400 MB
  Table detector: 200 MB
  Other: 250 MB
Total: ~1.35 GB

Cached to: ~/.cache/huggingface/
```

Subsequent runs use cached models (no download).

---

## Model Management

### Model Cache Location

```bash
# Default cache directory
~/.cache/huggingface/

# Alternative location
export HF_HOME=/path/to/cache
```

### Cache Size

```bash
# Check cache size
du -sh ~/.cache/huggingface/
# ~1.35 GB
```

### Clearing Cache

```bash
# Remove all cached models
rm -rf ~/.cache/huggingface/

# Next run will re-download
```

### Offline Mode

For air-gapped environments, pre-download models:

```bash
# On connected machine
python -c "from marker.converters.pdf import PdfConverter; PdfConverter()"

# Copy cache to offline machine
scp -r ~/.cache/huggingface/ offline-machine:~/.cache/
```

---

## Troubleshooting

### Model Download Fails

```bash
# Error: Failed to download model checkpoint

# Solution 1: Check network
curl -I https://huggingface.co

# Solution 2: Clear partial downloads
rm -rf ~/.cache/huggingface/

# Solution 3: Manual download (advanced)
# See Marker documentation
```

### Out of Memory

```bash
# Error: CUDA out of memory / RuntimeError: unable to allocate

# Solution 1: Use CPU mode
export TORCH_DEVICE=cpu
export CUDA_VISIBLE_DEVICES=""

# Solution 2: Reduce batch size
export MARKER_BATCH_MULTIPLIER=1
```

### Python Not Found

```bash
# Error: spawn python3 ENOENT

# Solution: Check venv path
ls -la venv/bin/python3

# Or recreate venv
python3 -m venv venv
source venv/bin/activate
pip install -r scripts/python-converters/requirements.txt
```

### Import Errors

```bash
# Error: ModuleNotFoundError: No module named 'marker'

# Solution: Reinstall
source venv/bin/activate
pip install --force-reinstall marker-pdf
```

### Slow Conversion

```bash
# Problem: Conversion takes very long

# Check: Are models cached?
ls ~/.cache/huggingface/

# Check: Is GPU available?
python -c "import torch; print(torch.cuda.is_available())"

# Enable GPU if available
export TORCH_DEVICE=cuda  # or mps for Apple
```

---

## Configuration Options

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `MARKER_TIMEOUT` | 900 | Timeout in seconds (15 min) |
| `TORCH_DEVICE` | auto | Force: cpu, cuda, mps |
| `CUDA_VISIBLE_DEVICES` | all | Limit GPU devices |
| `MARKER_BATCH_MULTIPLIER` | 2 | Batch size multiplier |
| `HF_HOME` | ~/.cache/huggingface | Model cache location |

### Usage Example

```bash
# Force CPU mode with extended timeout
TORCH_DEVICE=cpu MARKER_TIMEOUT=1800 npm run convert:pdf-to-md:marker
```

---

## Related Documentation

- [01-architecture.md](./01-architecture.md) - System architecture
- [02-quality-assessment.md](./02-quality-assessment.md) - Quality scoring
- [07-quick-reference.md](./07-quick-reference.md) - Quick commands

---

*Marker integration documented from: `marker-converter.py`, `subprocess-runner.ts`*
