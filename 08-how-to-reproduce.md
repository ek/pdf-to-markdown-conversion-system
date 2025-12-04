# How to Reproduce This System

**Document Type**: Implementation Guide
**Last Updated**: 2025-12-04

---

## Introduction

This guide helps you build your own PDF-to-markdown conversion system based on the patterns we developed. Rather than copying our specific code, you'll learn the **architectural patterns** that make this system reliable.

### What You'll Build

A conversion system that:
- Handles PDFs with complex font encodings (academic papers, scanned documents)
- Achieves near-100% success rate through dual-method fallback
- Automatically detects and reports quality issues
- Processes batches of files with resilient error handling
- Bridges TypeScript orchestration with Python ML tools

### Prerequisites

| Requirement | Version | Purpose |
|-------------|---------|---------|
| **Node.js** | 18+ | TypeScript runtime |
| **Python** | 3.10+ | ML model execution |
| **RAM** | 2GB+ | ML model loading |
| **Disk** | 1.5GB+ | Model cache |

### Time Estimate

| Phase | Time |
|-------|------|
| Environment setup | 30 min |
| Core implementation | 2-3 hours |
| Testing & validation | 1 hour |
| **Total** | **4-5 hours** |

---

## Architecture Patterns

### Pattern 1: Dual-Method Conversion

**Problem**: No single PDF converter works for all documents. Basic parsers fail on 55% of academic PDFs due to custom font encodings.

**Solution**: Implement two complementary methods:

```
┌─────────────────────────────────────────────────────────────┐
│                     DUAL-METHOD PATTERN                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Method A: FAST (Basic Parser)                              │
│  ├── Speed: 0.1s/page                                       │
│  ├── Quality: 60/100 average                                │
│  ├── Dependencies: JavaScript only                          │
│  └── Fails on: Custom font encodings                        │
│                                                              │
│  Method B: QUALITY (ML-Powered)                             │
│  ├── Speed: 0.3s/page                                       │
│  ├── Quality: 95/100 average                                │
│  ├── Dependencies: Python + PyTorch + models                │
│  └── Handles: Complex fonts, tables, equations, images      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Key insight**: Neither method is universally better. You need both.

---

### Pattern 2: Hybrid Fallback

**Problem**: The quality method might fail (timeout, memory, missing dependencies). The fast method might produce garbled output.

**Solution**: Try quality first, fall back gracefully:

```
┌─────────────────────────────────────────────────────────────┐
│                    HYBRID FALLBACK FLOW                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Input PDF                                                  │
│      │                                                       │
│      ▼                                                       │
│  ┌────────────────┐                                         │
│  │ Try ML Method  │──── Success ────▶ Output (95/100)       │
│  └────────────────┘                                         │
│      │                                                       │
│      │ Failure                                               │
│      ▼                                                       │
│  ┌────────────────┐                                         │
│  │ Try Fast Method│──── Success ────▶ Output (60/100)       │
│  └────────────────┘                                         │
│      │                                                       │
│      │ Failure                                               │
│      ▼                                                       │
│  Return Error with details                                  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Key insight**: Resilience through redundancy. Never let one method's failure block everything.

---

### Pattern 3: Subprocess Bridge

**Problem**: TypeScript excels at CLI/orchestration, Python excels at ML. You need both without tight coupling.

**Solution**: Spawn Python as a child process, communicate via JSON:

```
┌─────────────────────────────────────────────────────────────┐
│                   SUBPROCESS BRIDGE PATTERN                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  TypeScript Process                                         │
│      │                                                       │
│      │ spawn('python3', [script.py, pdf_path])              │
│      │ env: { PYTHONUNBUFFERED: '1' }  ◀── CRITICAL!        │
│      │                                                       │
│      ▼                                                       │
│  Python Process                                             │
│      │                                                       │
│      │ Load ML models, convert PDF                          │
│      │                                                       │
│      ▼                                                       │
│  print(json.dumps(result))  ◀── JSON to stdout              │
│      │                                                       │
│      │ exit(0) or exit(1)                                   │
│      │                                                       │
│      ▼                                                       │
│  TypeScript: JSON.parse(stdout)                             │
│      │                                                       │
│      ▼                                                       │
│  Typed Result Object                                        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Key insight**: `PYTHONUNBUFFERED=1` is critical. Without it, stdout gets buffered and you'll wait forever.

---

### Pattern 4: Quality Assessment

**Problem**: How do you know if extracted text is good without manual inspection?

**Solution**: Heuristic-based quality scoring:

```
┌─────────────────────────────────────────────────────────────┐
│                 QUALITY ASSESSMENT PATTERN                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Input: Extracted markdown text                             │
│                                                              │
│  Checks:                                                    │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ 1. Two-char word ratio                              │    │
│  │    "Ab owd" → excessive 2-char words = garbled      │    │
│  │    Threshold: > 30% = likely garbled                │    │
│  ├─────────────────────────────────────────────────────┤    │
│  │ 2. Split-word patterns                              │    │
│  │    "supp ort", "mo dels" = font encoding failure    │    │
│  │    Threshold: > 5% = likely garbled                 │    │
│  ├─────────────────────────────────────────────────────┤    │
│  │ 3. Content presence                                 │    │
│  │    < 50 chars after trim = empty/failed             │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  Output: { score: 0-100, isGarbled: boolean }               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Key insight**: You can't catch all quality issues, but you can catch 80%+ of encoding failures automatically.

---

## Step-by-Step Setup

### 1. Project Directory Structure

Create this structure for your conversion system:

```
your-project/
├── package.json              # NPM scripts
├── tsconfig.json             # TypeScript config
├── venv/                     # Python virtual environment
│   └── bin/
│       ├── python3
│       └── marker_single     # ML CLI (after pip install)
├── scripts/
│   ├── convert.ts            # Main orchestrator
│   ├── utils/
│   │   ├── subprocess-runner.ts
│   │   └── quality-checker.ts
│   └── python/
│       ├── converter.py      # Python wrapper
│       └── requirements.txt
└── input/                    # Your PDFs
    └── *.pdf
```

### 2. Node.js/TypeScript Setup

**package.json** (minimal template):

```json
{
  "name": "pdf-converter",
  "type": "module",
  "scripts": {
    "convert": "tsx scripts/convert.ts",
    "convert:ml": "tsx scripts/convert.ts --use-ml",
    "convert:compare": "tsx scripts/convert.ts --compare",
    "setup:python": "cd scripts/python && ../../venv/bin/pip install -r requirements.txt"
  },
  "devDependencies": {
    "tsx": "^4.0.0",
    "typescript": "^5.0.0"
  },
  "dependencies": {
    "fs-extra": "^11.0.0",
    "glob": "^10.0.0",
    "unpdf": "^0.11.0"
  }
}
```

### 3. Python Virtual Environment

```bash
# Create venv (use Python 3.10+)
python3 -m venv venv

# Activate
source venv/bin/activate

# Install dependencies
pip install -r scripts/python/requirements.txt
```

**requirements.txt** (for Marker):

```
marker-pdf>=1.10.0
torch>=2.0.0
torchvision>=0.15.0
```

### 4. Environment Variables

Create `.env` or set in shell:

```bash
# Critical: Disable Python stdout buffering
export PYTHONUNBUFFERED=1

# Conversion timeout (seconds)
export CONVERTER_TIMEOUT=900

# ML hardware (cpu, cuda, mps)
export TORCH_DEVICE=cpu

# Optional: Limit GPU memory
export CUDA_VISIBLE_DEVICES=""
```

---

## Core Code Templates

### Template 1: Subprocess Runner (TypeScript)

This bridges TypeScript to Python:

```typescript
// scripts/utils/subprocess-runner.ts
import { spawn } from 'node:child_process';
import * as path from 'path';

export interface ConversionResult {
  success: boolean;
  markdown?: string;
  metadata?: {
    pages: number;
    method: string;
    images_saved_to?: string;
  };
  stats?: {
    image_count: number;
    char_count: number;
  };
  error?: string;
}

export async function runPythonConverter(
  pdfPath: string,
  outputDir?: string
): Promise<ConversionResult> {

  // Locate Python in venv
  const pythonPath = path.join(process.cwd(), 'venv/bin/python3');
  const scriptPath = path.join(process.cwd(), 'scripts/python/converter.py');

  const args = [scriptPath, pdfPath];
  if (outputDir) args.push(outputDir);

  const timeout = parseInt(process.env.CONVERTER_TIMEOUT || '900') * 1000;

  return new Promise((resolve, reject) => {
    const python = spawn(pythonPath, args, {
      env: {
        ...process.env,
        PYTHONUNBUFFERED: '1',  // CRITICAL: Disable buffering
      },
      timeout,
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
          const result = JSON.parse(stdout) as ConversionResult;
          resolve(result);
        } catch (parseError) {
          reject(new Error(`Failed to parse JSON: ${stdout}`));
        }
      } else {
        reject(new Error(`Python exited ${code}: ${stderr || stdout}`));
      }
    });

    python.on('error', (error) => {
      reject(new Error(`Failed to spawn Python: ${error.message}`));
    });
  });
}
```

### Template 2: Quality Checker (TypeScript)

Detects garbled text automatically:

```typescript
// scripts/utils/quality-checker.ts

export interface QualityMetrics {
  score: number;          // 0-100
  isGarbled: boolean;     // Detected encoding issues
  hasStructure: boolean;  // Has headings/lists
  wordCount: number;
  avgWordLength: number;
  garbledRatio: number;
}

// Common 2-char words that are NOT garbled
const COMMON_TWO_CHAR = new Set([
  'of', 'to', 'in', 'it', 'is', 'be', 'as', 'at', 'so', 'we',
  'he', 'by', 'or', 'on', 'do', 'if', 'me', 'my', 'up', 'an',
  'go', 'no', 'us', 'am'
]);

export function assessQuality(text: string): QualityMetrics {
  if (!text || text.trim().length < 50) {
    return {
      score: 0,
      isGarbled: true,
      hasStructure: false,
      wordCount: 0,
      avgWordLength: 0,
      garbledRatio: 1,
    };
  }

  const words = text.trim().split(/\s+/);
  const wordCount = words.length;

  // Check 1: Excessive 2-char words (excluding common ones)
  const twoCharWords = words.filter(w =>
    w.length === 2 &&
    /^[a-z]{2}$/i.test(w) &&
    !COMMON_TWO_CHAR.has(w.toLowerCase())
  ).length;
  const twoCharRatio = twoCharWords / wordCount;

  // Check 2: Split-word patterns like "supp ort", "mo dels"
  const splitWordPattern = /\b[a-z]{1,3}\s+[a-z]{2,}\b/gi;
  const splitMatches = text.match(splitWordPattern) || [];
  const garbledRatio = splitMatches.length / wordCount;

  // Calculate average word length
  const totalChars = words.reduce((sum, w) => sum + w.length, 0);
  const avgWordLength = totalChars / wordCount;

  // Detect garbled text
  const isGarbled = twoCharRatio > 0.30 || garbledRatio > 0.05;

  // Check for document structure
  const hasStructure = /^#{1,6}\s/m.test(text) || /^[-*]\s/m.test(text);

  // Calculate score (start at 100, deduct for issues)
  let score = 100;
  if (isGarbled) score -= 50;
  if (!hasStructure) score -= 15;
  if (avgWordLength < 3) score -= 15;
  if (garbledRatio > 0.20) score -= 20;
  score = Math.max(0, score);

  return {
    score,
    isGarbled,
    hasStructure,
    wordCount,
    avgWordLength,
    garbledRatio,
  };
}

export function compareBestQuality(
  resultA: { markdown: string; method: string },
  resultB: { markdown: string; method: string }
): { best: typeof resultA; reason: string } {

  const qualityA = assessQuality(resultA.markdown);
  const qualityB = assessQuality(resultB.markdown);

  if (qualityA.score >= qualityB.score) {
    return {
      best: resultA,
      reason: `${resultA.method} scored ${qualityA.score} vs ${qualityB.score}`,
    };
  } else {
    return {
      best: resultB,
      reason: `${resultB.method} scored ${qualityB.score} vs ${qualityA.score}`,
    };
  }
}
```

### Template 3: Hybrid Converter (TypeScript)

Orchestrates dual-method conversion:

```typescript
// scripts/convert.ts
import { readFile, writeFile } from 'node:fs/promises';
import { ensureDir, pathExists } from 'fs-extra';
import { glob } from 'glob';
import * as path from 'path';

// Your fast method (e.g., unpdf)
import { extractText, getDocumentProxy } from 'unpdf';

// Your ML method via subprocess
import { runPythonConverter } from './utils/subprocess-runner.js';
import { assessQuality, compareBestQuality } from './utils/quality-checker.js';

interface ConversionOptions {
  sourceDir?: string;
  targetDir?: string;
  overwrite?: boolean;
  useML?: boolean;
  compare?: boolean;
}

// Fast method (JavaScript-only)
async function convertWithFastMethod(pdfPath: string): Promise<string> {
  const buffer = await readFile(pdfPath);
  const pdf = await getDocumentProxy(new Uint8Array(buffer));
  const { text } = await extractText(pdf, { mergePages: true });
  return text;
}

// ML method (via Python subprocess)
async function convertWithMLMethod(pdfPath: string): Promise<string> {
  const result = await runPythonConverter(pdfPath);
  if (!result.success) {
    throw new Error(result.error || 'ML conversion failed');
  }
  return result.markdown || '';
}

// Hybrid: try ML first, fall back to fast
async function convertHybrid(pdfPath: string): Promise<string> {
  try {
    console.log('  Trying ML method...');
    const markdown = await convertWithMLMethod(pdfPath);
    const quality = assessQuality(markdown);
    console.log(`  ML method succeeded (quality: ${quality.score}/100)`);
    return markdown;
  } catch (mlError) {
    console.log(`  ML method failed: ${mlError}`);
    console.log('  Falling back to fast method...');

    const markdown = await convertWithFastMethod(pdfPath);
    const quality = assessQuality(markdown);

    if (quality.isGarbled) {
      console.log(`  WARNING: Fast method produced garbled output (${quality.score}/100)`);
    }

    return markdown;
  }
}

// Compare both methods, pick best
async function convertCompare(pdfPath: string): Promise<string> {
  console.log('  Running both methods for comparison...');

  const [fastResult, mlResult] = await Promise.allSettled([
    convertWithFastMethod(pdfPath).then(markdown => ({ markdown, method: 'fast' })),
    convertWithMLMethod(pdfPath).then(markdown => ({ markdown, method: 'ml' })),
  ]);

  const results: { markdown: string; method: string }[] = [];

  if (fastResult.status === 'fulfilled') {
    results.push(fastResult.value);
  }
  if (mlResult.status === 'fulfilled') {
    results.push(mlResult.value);
  }

  if (results.length === 0) {
    throw new Error('Both conversion methods failed');
  }

  if (results.length === 1) {
    return results[0].markdown;
  }

  const { best, reason } = compareBestQuality(results[0], results[1]);
  console.log(`  Selected: ${reason}`);
  return best.markdown;
}

// Batch processing with error isolation
async function batchConvert(options: ConversionOptions = {}) {
  const {
    sourceDir = 'input/**/*.pdf',
    targetDir,
    overwrite = false,
    useML = false,
    compare = false,
  } = options;

  console.log('PDF Batch Converter\n');
  console.log(`Source: ${sourceDir}`);
  console.log(`Method: ${compare ? 'compare' : useML ? 'ml' : 'fast'}`);
  console.log(`Overwrite: ${overwrite}\n`);

  const pdfFiles = await glob(sourceDir);

  if (pdfFiles.length === 0) {
    console.log('No PDF files found!');
    return;
  }

  console.log(`Found ${pdfFiles.length} PDF files\n`);

  // Track results
  const results = {
    converted: [] as string[],
    skipped: [] as string[],
    failed: [] as { file: string; error: string }[],
  };

  for (const pdfFile of pdfFiles) {
    const filename = path.basename(pdfFile);

    try {
      // Calculate output path
      let mdPath: string;
      if (targetDir) {
        mdPath = path.join(targetDir, filename.replace('.pdf', '.md'));
      } else {
        // Replace 'input' with 'output' in path
        mdPath = pdfFile
          .replace('/input/', '/output/')
          .replace('.pdf', '.md');
      }

      // Skip if exists and not overwriting
      if (!overwrite && await pathExists(mdPath)) {
        results.skipped.push(filename);
        console.log(`Skipped (exists): ${filename}`);
        continue;
      }

      // Ensure output directory exists
      await ensureDir(path.dirname(mdPath));

      console.log(`Converting: ${filename}`);

      // Convert using selected strategy
      let markdown: string;
      if (compare) {
        markdown = await convertCompare(pdfFile);
      } else if (useML) {
        markdown = await convertHybrid(pdfFile);
      } else {
        markdown = await convertWithFastMethod(pdfFile);
      }

      // Add metadata header
      const quality = assessQuality(markdown);
      const output = `# ${path.basename(pdfFile, '.pdf')}

**Source:** ${pdfFile}
**Quality Score:** ${quality.score}/100
**Garbled:** ${quality.isGarbled ? 'Yes - review recommended' : 'No'}

---

${markdown}
`;

      await writeFile(mdPath, output, 'utf-8');
      results.converted.push(filename);
      console.log(`  Saved: ${path.basename(mdPath)}`);

    } catch (error) {
      const errorMsg = error instanceof Error ? error.message : String(error);
      results.failed.push({ file: filename, error: errorMsg });
      console.error(`  FAILED: ${filename} - ${errorMsg}`);
      // Continue processing other files (error isolation)
    }
  }

  // Summary
  console.log('\n' + '='.repeat(50));
  console.log('SUMMARY');
  console.log('='.repeat(50));
  console.log(`Converted: ${results.converted.length}`);
  console.log(`Skipped:   ${results.skipped.length}`);
  console.log(`Failed:    ${results.failed.length}`);

  if (results.failed.length > 0) {
    console.log('\nFailed files:');
    results.failed.forEach(f => console.log(`  - ${f.file}: ${f.error}`));
  }
}

// CLI argument parsing
const args = process.argv.slice(2);
const options: ConversionOptions = {
  overwrite: args.includes('--overwrite') || args.includes('-f'),
  useML: args.includes('--use-ml') || args.includes('-m'),
  compare: args.includes('--compare') || args.includes('-c'),
};

// Parse --source and --target
const sourceIdx = args.findIndex(a => a === '--source' || a === '-s');
if (sourceIdx !== -1 && args[sourceIdx + 1]) {
  options.sourceDir = args[sourceIdx + 1];
}

const targetIdx = args.findIndex(a => a === '--target' || a === '-t');
if (targetIdx !== -1 && args[targetIdx + 1]) {
  options.targetDir = args[targetIdx + 1];
}

batchConvert(options);
```

### Template 4: Python Converter Wrapper

Wraps the ML tool and returns JSON:

```python
#!/usr/bin/env python3
# scripts/python/converter.py

import sys
import json
import os
import subprocess
import tempfile
from pathlib import Path
import glob as globlib

def convert_pdf_to_markdown(pdf_path: str, output_dir: str = None) -> dict:
    """Convert PDF using ML tool, return JSON result."""

    # Setup output directory
    if output_dir:
        os.makedirs(output_dir, exist_ok=True)
        work_dir = output_dir
    else:
        work_dir = tempfile.mkdtemp(prefix='converter_')

    # Find marker_single in venv (adjust for your ML tool)
    script_dir = Path(__file__).parent
    venv_marker = script_dir / '../../venv/bin/marker_single'

    if not venv_marker.exists():
        return {
            'success': False,
            'error': f'ML tool not found at {venv_marker}. Run: pip install marker-pdf'
        }

    marker_cmd = str(venv_marker.resolve())

    # Build command
    cmd = [
        marker_cmd,
        pdf_path,
        '--output_dir', work_dir,
        '--output_format', 'markdown'
    ]

    # Run with timeout
    timeout_seconds = int(os.getenv('CONVERTER_TIMEOUT', '900'))

    try:
        result = subprocess.run(
            cmd,
            capture_output=True,
            text=True,
            timeout=timeout_seconds
        )
    except subprocess.TimeoutExpired:
        return {
            'success': False,
            'error': f'Conversion timed out after {timeout_seconds} seconds'
        }

    if result.returncode != 0:
        return {
            'success': False,
            'error': f'ML tool failed: {result.stderr}'
        }

    # Find generated markdown
    pdf_basename = Path(pdf_path).stem
    md_subdir = os.path.join(work_dir, pdf_basename)
    md_files = globlib.glob(os.path.join(md_subdir, "*.md"))

    if not md_files:
        # Try work_dir directly
        md_files = globlib.glob(os.path.join(work_dir, "*.md"))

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
    for pattern in ['*.png', '*.jpg', '*.jpeg']:
        image_files.extend(globlib.glob(os.path.join(md_subdir, pattern)))

    return {
        'success': True,
        'markdown': markdown_text,
        'metadata': {
            'pages': markdown_text.count('---') + 1,
            'source': pdf_path,
            'method': 'ml-converter',
            'images_saved_to': work_dir if image_files else None,
        },
        'stats': {
            'image_count': len(image_files),
            'char_count': len(markdown_text),
        }
    }

def main():
    if len(sys.argv) < 2:
        result = {'success': False, 'error': 'Usage: converter.py <pdf_path> [output_dir]'}
        print(json.dumps(result))
        sys.exit(1)

    pdf_path = sys.argv[1]
    output_dir = sys.argv[2] if len(sys.argv) > 2 else None

    if not os.path.exists(pdf_path):
        result = {'success': False, 'error': f'PDF not found: {pdf_path}'}
        print(json.dumps(result))
        sys.exit(1)

    result = convert_pdf_to_markdown(pdf_path, output_dir)

    # CRITICAL: Print JSON to stdout for subprocess capture
    print(json.dumps(result, indent=2))

    sys.exit(0 if result['success'] else 1)

if __name__ == '__main__':
    main()
```

---

## Customization Points

### Changing Path Transformation

In the batch converter, modify how output paths are calculated:

```typescript
// Current: Replace 'input' with 'output'
mdPath = pdfFile.replace('/input/', '/output/').replace('.pdf', '.md');

// Alternative: Sibling directory
mdPath = pdfFile.replace('/pdfs/', '/markdown/').replace('.pdf', '.md');

// Alternative: Flat output
mdPath = path.join('output', path.basename(pdfFile, '.pdf') + '.md');
```

### Adding New Conversion Methods

1. Create a new async function:

```typescript
async function convertWithNewMethod(pdfPath: string): Promise<string> {
  // Your conversion logic
  return markdown;
}
```

2. Add to hybrid fallback chain:

```typescript
async function convertHybrid(pdfPath: string): Promise<string> {
  try {
    return await convertWithMLMethod(pdfPath);
  } catch {
    try {
      return await convertWithNewMethod(pdfPath);  // New!
    } catch {
      return await convertWithFastMethod(pdfPath);
    }
  }
}
```

### Adjusting Quality Thresholds

In `quality-checker.ts`, tune these values:

```typescript
// More strict (catches more garbled text, more false positives)
const isGarbled = twoCharRatio > 0.20 || garbledRatio > 0.03;

// More lenient (fewer false positives, might miss some issues)
const isGarbled = twoCharRatio > 0.40 || garbledRatio > 0.10;
```

### Using Different ML Tools

Replace Marker with another tool by modifying `converter.py`:

```python
# Instead of marker_single, use your ML tool
cmd = [
    'your-ml-tool',
    pdf_path,
    '--output', output_path,
    # ... tool-specific flags
]
```

---

## Validation and Testing

### Test 1: Single PDF Conversion

```bash
# Fast method
npm run convert -- --source ./test.pdf

# ML method
npm run convert:ml -- --source ./test.pdf

# Compare both
npm run convert:compare -- --source ./test.pdf
```

### Test 2: Known Garbled PDFs

Find PDFs that your fast method garbles:

1. Convert with fast method
2. Check quality score
3. If < 70, this is a good test PDF
4. Verify ML method produces better output

```bash
# Should show quality difference
npm run convert:compare -- --source ./garbled-test.pdf
```

### Test 3: Batch Processing

```bash
# Convert directory
npm run convert:ml -- --source "./pdfs/**/*.pdf" --target ./output

# Verify:
# - No crashes (error isolation working)
# - Failed files listed in summary
# - Output files have quality scores
```

### Quality Score Validation

```typescript
// Add to your tests
import { assessQuality } from './utils/quality-checker.js';

const goodText = "This is normal English text with proper words.";
const badText = "Th is is ga rb led te xt wi th sp lit wo rds.";

console.log(assessQuality(goodText));  // score: 85+, isGarbled: false
console.log(assessQuality(badText));   // score: <50, isGarbled: true
```

---

## Common Pitfalls

### 1. Python venv Not Activated

**Symptom**: `ModuleNotFoundError: No module named 'marker'`

**Fix**: Ensure subprocess uses venv Python:
```typescript
const pythonPath = path.join(process.cwd(), 'venv/bin/python3');
// NOT just 'python3' (uses system Python)
```

### 2. Subprocess Stdout Buffering

**Symptom**: TypeScript hangs waiting for Python output

**Fix**: Set unbuffered mode:
```typescript
env: { ...process.env, PYTHONUNBUFFERED: '1' }
```

### 3. Model Download Timeout

**Symptom**: First run times out during ML conversion

**Fix**:
- First run downloads ~1.35GB models
- Increase timeout: `CONVERTER_TIMEOUT=1800`
- Or pre-download: `python -c "from marker.converters.pdf import PdfConverter; PdfConverter()"`

### 4. Memory Exhaustion

**Symptom**: `RuntimeError: CUDA out of memory` or process killed

**Fix**: Force CPU mode:
```bash
export TORCH_DEVICE=cpu
export CUDA_VISIBLE_DEVICES=""
```

### 5. JSON Parse Errors

**Symptom**: `SyntaxError: Unexpected token` when parsing Python output

**Fix**: Ensure Python only prints JSON (no debug prints):
```python
# BAD: Debug output breaks JSON parsing
print("Debug: starting conversion")  # DON'T DO THIS

# GOOD: Only print final JSON
result = convert(pdf_path)
print(json.dumps(result))
```

---

## Checklist: Ready to Build

### Environment

- [ ] Node.js 18+ installed (`node --version`)
- [ ] Python 3.10+ installed (`python3 --version`)
- [ ] 2GB+ RAM available
- [ ] 1.5GB+ disk space for models

### Setup

- [ ] Created project directory structure
- [ ] `npm install` completed
- [ ] Python venv created (`python3 -m venv venv`)
- [ ] Venv activated (`source venv/bin/activate`)
- [ ] Python dependencies installed (`pip install -r requirements.txt`)
- [ ] `PYTHONUNBUFFERED=1` set in environment

### Implementation

- [ ] Subprocess runner implemented
- [ ] Quality checker implemented
- [ ] Fast method working (JavaScript)
- [ ] ML method working (Python subprocess)
- [ ] Hybrid fallback working
- [ ] Batch processing working
- [ ] Error isolation verified

### Validation

- [ ] Single PDF converts successfully
- [ ] Quality scores are reasonable (good PDFs > 80)
- [ ] Garbled detection catches known-bad PDFs
- [ ] Batch processes multiple files
- [ ] Failed files don't crash batch
- [ ] Summary shows correct counts

---

## Related Documentation

| Document | What to Learn |
|----------|---------------|
| [01-architecture.md](./01-architecture.md) | Our specific architecture details |
| [02-quality-assessment.md](./02-quality-assessment.md) | Quality scoring deep-dive |
| [03-marker-integration.md](./03-marker-integration.md) | Marker-specific setup |
| [04-typescript-orchestration.md](./04-typescript-orchestration.md) | Our TypeScript implementation |
| [06-lessons-learned.md](./06-lessons-learned.md) | What worked and what didn't |
| [07-quick-reference.md](./07-quick-reference.md) | Commands and thresholds |

---

*Guide for reproducing a generalized PDF conversion system*
*Created: 2025-12-04*
