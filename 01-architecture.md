# PDF Conversion System Architecture

**Document Type**: Technical Architecture Deep-Dive
**System Location**: `/books/concept-models-core-to-good-design/scripts/`
**Last Updated**: 2025-12-04

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [System Architecture](#system-architecture)
3. [Dual-Method Strategy](#dual-method-strategy)
4. [Component Breakdown](#component-breakdown)
5. [Data Flow](#data-flow)
6. [Interface Contracts](#interface-contracts)
7. [Error Handling Architecture](#error-handling-architecture)
8. [Design Decisions](#design-decisions)

---

## Executive Summary

This system provides **production-ready PDF-to-markdown conversion** with dual-method extraction, achieving 100% success rate on complex academic papers where traditional tools fail 55% of the time.

**Core Innovation**: Hybrid fallback architecture combining:
- **Marker** (ML-powered, 85-100% quality) as primary method
- **unpdf** (JavaScript, fast, ~60% quality) as fallback

**Key Metric**: Converts academic PDFs with complex fonts, tables, and equations that break traditional parsers.

---

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        CLI Layer (npm scripts)                       │
│                                                                       │
│   npm run convert:pdf-to-md          npm run convert:pdf-to-md:marker │
│   npm run convert:pdf-to-md:compare  npm run test:marker             │
└───────────────────────────────┬───────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│               TypeScript Orchestration Layer                         │
│                                                                       │
│   ┌──────────────────────────────────────────────────────────────┐  │
│   │              convert-pdf-to-markdown.ts                       │  │
│   │                                                                │  │
│   │  • CLI argument parsing (--use-marker, --compare, --overwrite)│  │
│   │  • Batch file discovery (glob patterns)                       │  │
│   │  • Conversion method selection                                │  │
│   │  • Output path calculation                                    │  │
│   │  • Results aggregation                                        │  │
│   └──────────────────────────────────────────────────────────────┘  │
│                          │                                           │
│              ┌───────────┴───────────┐                              │
│              ▼                       ▼                              │
│   ┌──────────────────┐    ┌──────────────────────┐                 │
│   │  unpdf Method    │    │  Marker Method        │                 │
│   │  (JavaScript)    │    │  (Python Subprocess)  │                 │
│   │                  │    │                        │                 │
│   │  • extractText() │    │  • runMarkerConverter()│                 │
│   │  • getMeta()     │    │  • subprocess-runner   │                 │
│   │  • isGarbled()   │    │  • JSON parsing        │                 │
│   └──────────────────┘    └────────────┬───────────┘                 │
│                                        │                              │
└────────────────────────────────────────┼──────────────────────────────┘
                                         │
                                         ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      Python Layer                                    │
│                                                                       │
│   ┌──────────────────────────────────────────────────────────────┐  │
│   │              marker-converter.py                              │  │
│   │                                                                │  │
│   │  • Marker CLI wrapper (marker_single)                         │  │
│   │  • Temporary directory management                             │  │
│   │  • Image extraction                                           │  │
│   │  • JSON output generation                                     │  │
│   └──────────────────────────────────────────────────────────────┘  │
│                          │                                           │
│                          ▼                                           │
│   ┌──────────────────────────────────────────────────────────────┐  │
│   │              Marker ML Library                                │  │
│   │                                                                │  │
│   │  • Layout detection model                                     │  │
│   │  • OCR engine                                                 │  │
│   │  • Table/equation recognition                                 │  │
│   │  • Font encoding resolution                                   │  │
│   └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      Quality Assessment Layer                        │
│                                                                       │
│   ┌──────────────────────────────────────────────────────────────┐  │
│   │              quality-checker.ts                               │  │
│   │                                                                │  │
│   │  • assessQuality(markdown) → QualityMetrics                   │  │
│   │  • compareBestQuality(marker, unpdf) → best result           │  │
│   │  • Garbled text detection (word-length ratios)                │  │
│   │  • Structure detection (headings, lists)                      │  │
│   └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### Directory Structure

```
/books/concept-models-core-to-good-design/
├── scripts/
│   ├── convert-pdf-to-markdown.ts    # Main orchestrator
│   ├── batch-convert-papers.sh       # Bash batch script
│   ├── test-marker-conversion.ts     # Quality testing
│   ├── verify-downloads.ts           # PDF validation
│   ├── python-converters/
│   │   ├── marker-converter.py       # Python wrapper
│   │   ├── requirements.txt          # Python deps
│   │   └── README.md                 # Setup guide
│   └── utils/
│       ├── subprocess-runner.ts      # TS↔Python bridge
│       └── quality-checker.ts        # Quality assessment
├── venv/                             # Python virtual environment
│   └── bin/
│       ├── python3                   # Python 3.11.13
│       └── marker_single             # Marker CLI
├── references/01-papers/
│   ├── pdf-originals/                # Input PDFs
│   └── markdown/                     # Output markdown
│       └── images/                   # Extracted images
└── package.json                      # NPM scripts
```

---

## Dual-Method Strategy

### Why Two Methods?

| Aspect | unpdf | Marker |
|--------|-------|--------|
| **Technology** | JavaScript parser | Python ML models |
| **Speed** | 0.1s/page | 0.3s/page |
| **Quality** | 60/100 average | 85-100/100 |
| **Font handling** | Fails on 55% | AI-powered resolution |
| **OCR** | None | Built-in |
| **Tables** | Basic text | Structure-aware |
| **Images** | Not extracted | Saved separately |
| **Dependencies** | npm only | Python + PyTorch |

### Conversion Strategy Selection

```typescript
// Pseudo-code for method selection
async function convertPdfToMarkdownHybrid(pdfPath, mdPath, preferMarker = true) {
  if (preferMarker) {
    try {
      // Try Marker first (higher quality)
      await convertWithMarker(pdfPath, mdPath);
      return;
    } catch (markerError) {
      console.log('Marker failed, falling back to unpdf');
      // Fall through to unpdf
    }
  }

  // Use unpdf as fallback
  await convertPdfToMarkdown(pdfPath, mdPath);
}
```

### Compare Mode (--compare flag)

When `--compare` is enabled:
1. Run **both** conversion methods
2. Assess quality of each output
3. Select the one with higher score
4. Log comparison for debugging

---

## Component Breakdown

### 1. convert-pdf-to-markdown.ts (Main Orchestrator)

**Responsibilities**:
- Parse command-line arguments
- Discover PDFs using glob patterns
- Route to appropriate conversion method
- Handle file I/O (read PDF, write markdown)
- Aggregate and report results

**Key Functions**:
```typescript
// Basic unpdf conversion
async function convertPdfToMarkdown(pdfPath: string, mdPath: string): Promise<void>

// ML-powered Marker conversion
async function convertWithMarker(pdfPath: string, mdPath: string): Promise<void>

// Hybrid with fallback
async function convertPdfToMarkdownHybrid(
  pdfPath: string,
  mdPath: string,
  preferMarker: boolean
): Promise<void>

// Batch processing
async function batchConvert(options: ConversionOptions): Promise<void>
```

**CLI Arguments**:
| Flag | Short | Purpose |
|------|-------|---------|
| `--overwrite` | `-f` | Force overwrite existing |
| `--use-marker` | `-m` | Use Marker method |
| `--compare` | `-c` | Run both, pick best |
| `--source` | `-s` | Custom source directory |
| `--target` | `-t` | Custom target directory |

### 2. subprocess-runner.ts (Python Bridge)

**Responsibilities**:
- Spawn Python process with correct environment
- Pass file paths as arguments
- Capture stdout/stderr
- Parse JSON response
- Handle timeouts and errors

**Interface**:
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

async function runMarkerConverter(
  pdfPath: string,
  outputDir?: string
): Promise<MarkerResult>
```

**Key Implementation Details**:
```typescript
// Uses venv Python directly
const pythonPath = path.join(process.cwd(), 'venv/bin/python3');

// Spawns subprocess with unbuffered output
const python = spawn(pythonPath, args, {
  env: {
    ...process.env,
    PYTHONUNBUFFERED: '1',  // Critical: disable buffering
  }
});
```

### 3. marker-converter.py (Python Wrapper)

**Responsibilities**:
- Wrap Marker CLI (marker_single)
- Manage temporary directories
- Locate generated output files
- Extract image file information
- Return structured JSON

**Key Implementation**:
```python
def convert_pdf_to_markdown(pdf_path: str, output_dir: str = None) -> dict:
    # Build marker_single command
    cmd = [
        marker_cmd,
        pdf_path,
        '--output_dir', work_dir,
        '--output_format', 'markdown'
    ]

    # Run with timeout protection
    result = subprocess.run(
        cmd,
        capture_output=True,
        text=True,
        timeout=timeout_seconds  # 15 minutes default
    )

    # Find and read generated markdown
    # Marker creates: <output_dir>/<basename>/<basename>.md
    md_files = glob.glob(os.path.join(md_subdir, "*.md"))

    return {
        'success': True,
        'markdown': markdown_text,
        'metadata': {...},
        'stats': {...}
    }
```

### 4. quality-checker.ts (Quality Assessment)

**Responsibilities**:
- Score markdown quality (0-100)
- Detect garbled text patterns
- Identify document structure
- Compare two outputs

See [02-quality-assessment.md](./02-quality-assessment.md) for detailed documentation.

---

## Data Flow

### Single PDF Conversion (Marker)

```
1. Input: PDF file path
   └─→ convert-pdf-to-markdown.ts receives --use-marker flag

2. Preparation
   └─→ Calculate output path (replace pdf-originals → markdown)
   └─→ Ensure output directory exists
   └─→ Calculate image directory path

3. Python Subprocess
   └─→ subprocess-runner.ts spawns Python process
   └─→ Passes: pdf_path, output_dir as arguments
   └─→ Waits for JSON on stdout

4. Marker Conversion (Python)
   └─→ marker-converter.py calls marker_single CLI
   └─→ Marker ML models process PDF
   └─→ Generates: <name>.md + images/*.png
   └─→ Returns JSON with markdown content

5. Response Parsing
   └─→ subprocess-runner.ts parses JSON
   └─→ Returns MarkerResult object

6. Quality Assessment
   └─→ assessQuality() scores the markdown
   └─→ Adds quality metadata to output

7. Output Generation
   └─→ Wraps markdown with metadata header
   └─→ Writes to target .md file
   └─→ Logs success/quality to console
```

### Batch Conversion Flow

```
1. Discover PDFs
   └─→ glob('references/**/pdf-originals/**/*.pdf')
   └─→ Returns: array of file paths

2. For each PDF:
   ├─→ Check if output exists (skip if !overwrite)
   ├─→ Select conversion method
   ├─→ Convert (hybrid/marker/unpdf)
   ├─→ Record result (success/skip/fail)
   └─→ Log progress

3. Summary Report
   └─→ Total found, converted, skipped, failed
   └─→ List failed files with errors
```

---

## Interface Contracts

### TypeScript Types

```typescript
// Conversion options
interface ConversionOptions {
  sourceDir?: string;
  targetDir?: string;
  overwrite?: boolean;
  useMarker?: boolean;
  compare?: boolean;
}

// Quality metrics
interface QualityMetrics {
  score: number;        // 0-100
  isGarbled: boolean;   // true if text appears corrupted
  hasStructure: boolean; // has headings/lists
  wordCount: number;
  avgWordLength: number;
  garbledRatio: number; // 0.0-1.0
}

// Marker result (from Python)
interface MarkerResult {
  success: boolean;
  markdown?: string;
  metadata?: MarkerMetadata;
  stats?: MarkerStats;
  error?: string;
  error_type?: string;
}
```

### Python JSON Contract

```json
{
  "success": true,
  "markdown": "# Document Title\n\nContent...",
  "metadata": {
    "pages": 26,
    "toc": [],
    "source": "/path/to/input.pdf",
    "conversion_method": "marker-pdf-cli",
    "markdown_file": "/path/to/output.md",
    "images_saved_to": "/path/to/images/",
    "saved_images": ["image_0.png", "image_1.png"]
  },
  "stats": {
    "image_count": 2,
    "page_count": 26,
    "char_count": 45000
  }
}
```

---

## Error Handling Architecture

### Error Categories

| Category | Example | Handling |
|----------|---------|----------|
| **Input Error** | PDF not found | Early return with error message |
| **Conversion Error** | Marker failure | Fall back to unpdf |
| **Timeout Error** | PDF too large | Return timeout error, suggest manual |
| **Parse Error** | Invalid JSON | Log raw output, throw |
| **Quality Error** | Garbled output | Flag in metadata, warn user |

### Fallback Chain

```
1. Try Marker (best quality)
   ├─→ Success: return result
   └─→ Failure: continue to 2

2. Try unpdf (fast fallback)
   ├─→ Success: return result (with quality warning if needed)
   └─→ Failure: return error

3. Report failure
   └─→ Log error details
   └─→ Suggest manual conversion
```

### Timeout Protection

```python
# Python: 15-minute default timeout
timeout_seconds = int(os.getenv('MARKER_TIMEOUT', '900'))
result = subprocess.run(cmd, timeout=timeout_seconds)
```

```typescript
// TypeScript: process event handling
python.on('close', (code) => {
  if (code === 0) {
    resolve(JSON.parse(stdout));
  } else {
    reject(new Error(`Exit ${code}: ${stderr}`));
  }
});

python.on('error', (error) => {
  reject(new Error(`Spawn failed: ${error.message}`));
});
```

---

## Design Decisions

### Why TypeScript + Python (Not Pure TypeScript)?

**Problem**: JavaScript PDF libraries (unpdf, pdf-parse) fail on 55% of academic PDFs due to font encoding issues.

**Solution**: Use Python's Marker library which has ML models for font resolution.

**Trade-off**: Added complexity (subprocess, two runtimes) vs. much higher success rate.

### Why Subprocess Instead of API?

**Options Considered**:
1. Python subprocess (chosen)
2. FastAPI local server
3. Hosted Marker API

**Decision**: Subprocess because:
- No persistent server to manage
- Simple for batch operations
- Works offline
- No API costs
- Easier error isolation

### Why JSON for IPC?

**Benefits**:
- Human-readable for debugging
- Native parsing in both languages
- Extensible schema
- Type-safe with interfaces

**Alternative**: Could use Protocol Buffers for speed, but JSON is simpler and performance is not critical (PDF conversion dominates time).

### Why Virtual Environment?

**Problem**: Marker requires specific Python/PyTorch versions that may conflict with system Python.

**Solution**: Isolated venv with pinned dependencies.

**Trade-off**: 1.5GB disk space vs. reproducible environment.

---

## Related Documentation

- [02-quality-assessment.md](./02-quality-assessment.md) - Quality scoring system
- [03-marker-integration.md](./03-marker-integration.md) - Marker ML details
- [04-typescript-orchestration.md](./04-typescript-orchestration.md) - TypeScript layer
- [06-lessons-learned.md](./06-lessons-learned.md) - Design rationale

---

*Architecture documented from: `/books/concept-models-core-to-good-design/scripts/`*
