# TypeScript Orchestration Layer

**Document Type**: Implementation Guide
**Source File**: `/books/concept-models-core-to-good-design/scripts/convert-pdf-to-markdown.ts`
**Last Updated**: 2025-12-04

---

## Table of Contents

1. [Overview](#overview)
2. [Main Script Walkthrough](#main-script-walkthrough)
3. [Command-Line Interface](#command-line-interface)
4. [Conversion Functions](#conversion-functions)
5. [Batch Processing](#batch-processing)
6. [Path Handling](#path-handling)
7. [NPM Scripts](#npm-scripts)
8. [Extending the System](#extending-the-system)

---

## Overview

The TypeScript orchestration layer (`convert-pdf-to-markdown.ts`) is the **entry point** for all PDF conversions. It:

1. Parses command-line arguments
2. Discovers PDF files using glob patterns
3. Routes to appropriate conversion method (unpdf or Marker)
4. Manages file I/O (read PDF, write markdown)
5. Reports results and errors

### Key Responsibilities

| Component | Purpose |
|-----------|---------|
| CLI parsing | Handle flags like `--use-marker`, `--overwrite` |
| File discovery | Find PDFs matching glob patterns |
| Method selection | Choose unpdf vs Marker based on flags |
| Quality integration | Add quality scores to output |
| Error handling | Graceful fallback and reporting |

---

## Main Script Walkthrough

### Imports and Dependencies

```typescript
import { ensureDir, pathExists } from 'fs-extra';
import { readFile, writeFile } from 'node:fs/promises';
import * as path from 'path';
import { glob } from 'glob';
import { extractText, getDocumentProxy, getMeta } from 'unpdf';
import { runMarkerConverter } from './utils/subprocess-runner.js';
import { assessQuality, compareBestQuality } from './utils/quality-checker.js';
```

### Dependencies Explained

| Package | Purpose |
|---------|---------|
| `fs-extra` | File system utilities (ensureDir, pathExists) |
| `glob` | Pattern-based file discovery |
| `unpdf` | JavaScript PDF extraction |
| `subprocess-runner` | Local: Python bridge |
| `quality-checker` | Local: Quality assessment |

### Options Interface

```typescript
interface ConversionOptions {
  sourceDir?: string;    // Source glob pattern
  targetDir?: string;    // Override output directory
  overwrite?: boolean;   // Force overwrite existing
  useMarker?: boolean;   // Use Marker method
  compare?: boolean;     // Run both, pick best
}
```

---

## Command-Line Interface

### Argument Parsing

```typescript
// Parse command line arguments
const args = process.argv.slice(2);
const options: ConversionOptions = {
  overwrite: args.includes('--overwrite') || args.includes('-f'),
  useMarker: args.includes('--use-marker') || args.includes('-m'),
  compare: args.includes('--compare') || args.includes('-c')
};

// Check for custom source directory
const sourceDirIndex = args.findIndex(arg => arg === '--source' || arg === '-s');
if (sourceDirIndex !== -1 && args[sourceDirIndex + 1]) {
  options.sourceDir = args[sourceDirIndex + 1];
}

// Check for custom target directory
const targetDirIndex = args.findIndex(arg => arg === '--target' || arg === '-t');
if (targetDirIndex !== -1 && args[targetDirIndex + 1]) {
  options.targetDir = args[targetDirIndex + 1];
}
```

### Available Flags

| Flag | Short | Type | Default | Description |
|------|-------|------|---------|-------------|
| `--overwrite` | `-f` | boolean | false | Force overwrite existing files |
| `--use-marker` | `-m` | boolean | false | Use Marker ML conversion |
| `--compare` | `-c` | boolean | false | Run both methods, select best |
| `--source` | `-s` | string | `references/**/pdf-originals` | Source glob pattern |
| `--target` | `-t` | string | (derived) | Custom output directory |

### Usage Examples

```bash
# Basic conversion (unpdf only)
npm run convert:pdf-to-md

# Use Marker for all PDFs
npm run convert:pdf-to-md:marker

# Compare both methods
npm run convert:pdf-to-md:compare

# Custom source with overwrite
npm run convert:pdf-to-md -- --source ./pdfs --overwrite

# Single file conversion
npm run convert:pdf-to-md -- --source ./doc.pdf --target ./output.md -m
```

---

## Conversion Functions

### 1. Basic unpdf Conversion

```typescript
async function convertPdfToMarkdown(pdfPath: string, mdPath: string): Promise<void> {
  try {
    // Read PDF file
    const buffer = await readFile(pdfPath);
    const pdf = await getDocumentProxy(new Uint8Array(buffer));

    // Extract text and metadata
    const { totalPages, text } = await extractText(pdf, { mergePages: true });
    const { info, metadata } = await getMeta(pdf);

    // Check for garbled text
    const garbled = isTextGarbled(text);
    if (garbled) {
      console.log('  WARNING: Extracted text appears garbled');
    }

    const warningNote = garbled
      ? '\n**WARNING:** Text extraction may be garbled due to font encoding issues.\n'
      : '';

    // Generate markdown with metadata header
    const markdown = `# ${metadata.Title || path.basename(pdfPath, '.pdf')}

**Source PDF:** ${pdfPath}
**Pages:** ${totalPages}
**Author:** ${metadata.Author || 'Unknown'}
**Subject:** ${metadata.Subject || 'N/A'}
**Keywords:** ${metadata.Keywords || 'N/A'}
**Conversion Method:** unpdf${warningNote}

---

${text}

---

*Converted from PDF: ${path.basename(pdfPath)} using unpdf*
`;

    await writeFile(mdPath, markdown, 'utf-8');
  } catch (error) {
    throw new Error(`PDF conversion failed: ${error}`);
  }
}
```

### Garbled Text Detection (inline helper)

```typescript
function isTextGarbled(text: string): boolean {
  if (!text || text.trim().length < 50) return true;

  const sample = text.substring(0, 2000);
  const words = sample.trim().split(/\s+/);

  // Count excessive 2-character words
  const twoCharWords = words.filter(w =>
    w.length === 2 && /^[a-z]{2}$/i.test(w)
  ).length;
  const twoCharRatio = twoCharWords / words.length;

  // Match split-word patterns
  const garbledMatches = sample.match(/\b[a-z]{1,2} [a-z]{2,}\b/gi) || [];
  const garbledRatio = garbledMatches.length / words.length;

  return twoCharRatio > 0.25 || garbledRatio > 0.15;
}
```

### 2. Marker Conversion

```typescript
async function convertWithMarker(pdfPath: string, mdPath: string): Promise<void> {
  try {
    // Calculate image output directory
    const imageDir = path.join(
      path.dirname(mdPath),
      'images',
      path.basename(pdfPath, '.pdf')
    );

    // Run Marker via subprocess
    const result = await runMarkerConverter(pdfPath, imageDir);

    if (!result.success) {
      throw new Error(result.error || 'Marker conversion failed');
    }

    // Assess quality
    const quality = assessQuality(result.markdown || '');
    const warningNote = quality.isGarbled
      ? '\n**WARNING:** Marker detected potential text quality issues.\n'
      : '';

    // Generate enhanced markdown
    const markdown = `# ${path.basename(pdfPath, '.pdf')}

**Source PDF:** ${pdfPath}
**Pages:** ${result.metadata?.pages || 'Unknown'}
**Conversion Method:** ${result.metadata?.conversion_method || 'marker-pdf'}
**Quality Score:** ${quality.score}/100
**Images Extracted:** ${result.stats?.image_count || 0}${warningNote}

---

${result.markdown}

---

*Converted using Marker (ML-powered PDF converter)*
${result.metadata?.images_saved_to ? `*Images saved to: ${result.metadata.images_saved_to}*` : ''}
`;

    await writeFile(mdPath, markdown, 'utf-8');
    console.log(`  Marker conversion complete (quality: ${quality.score}/100)`);
  } catch (error) {
    throw new Error(`Marker conversion failed: ${error}`);
  }
}
```

### 3. Hybrid Conversion (with fallback)

```typescript
async function convertPdfToMarkdownHybrid(
  pdfPath: string,
  mdPath: string,
  preferMarker: boolean = true
): Promise<void> {
  if (preferMarker) {
    try {
      // Try Marker first (higher quality)
      await convertWithMarker(pdfPath, mdPath);
      return;
    } catch (markerError) {
      console.log(`  Marker failed, falling back to unpdf: ${markerError}`);
      // Fall through to unpdf
    }
  }

  // Use unpdf as fallback
  await convertPdfToMarkdown(pdfPath, mdPath);
}
```

---

## Batch Processing

### batchConvert Function

```typescript
async function batchConvert(options: ConversionOptions = {}): Promise<void> {
  const {
    sourceDir = 'references/**/pdf-originals',
    targetDir,
    overwrite = false,
    useMarker = false,
    compare = false
  } = options;

  console.log('Batch PDF to Markdown Converter\n');
  console.log(`Source pattern: ${sourceDir}/*.pdf`);
  console.log(`Overwrite existing: ${overwrite}`);
  console.log(`Conversion method: ${useMarker ? 'Marker (hybrid)' : 'unpdf only'}`);
  console.log(`Compare quality: ${compare}\n`);

  // Find all PDF files
  const pdfFiles = await glob(`${sourceDir}/**/*.pdf`);

  if (pdfFiles.length === 0) {
    console.log('No PDF files found!');
    return;
  }

  console.log(`Found ${pdfFiles.length} PDF files\n`);

  // Track results
  const results = {
    converted: [] as string[],
    skipped: [] as string[],
    failed: [] as { file: string; error: string }[]
  };

  for (const pdfFile of pdfFiles) {
    try {
      // Calculate output path
      let mdPath: string;
      if (targetDir) {
        const filename = path.basename(pdfFile, '.pdf') + '.md';
        mdPath = path.join(targetDir, filename);
      } else {
        // Replace 'pdf-originals' with 'markdown'
        mdPath = pdfFile
          .replace('/pdf-originals/', '/markdown/')
          .replace('.pdf', '.md');
      }

      // Skip if exists and not overwriting
      if (!overwrite && await pathExists(mdPath)) {
        results.skipped.push(path.basename(pdfFile));
        console.log(`Skipped (exists): ${path.basename(pdfFile)}`);
        continue;
      }

      // Ensure output directory exists
      await ensureDir(path.dirname(mdPath));

      // Convert
      console.log(`Converting: ${path.basename(pdfFile)}`);

      if (useMarker) {
        await convertPdfToMarkdownHybrid(pdfFile, mdPath, true);
      } else {
        await convertPdfToMarkdown(pdfFile, mdPath);
      }

      results.converted.push(path.basename(pdfFile));
      console.log(`Converted: ${path.basename(mdPath)}`);

    } catch (error) {
      const errorMsg = error instanceof Error ? error.message : String(error);
      results.failed.push({ file: path.basename(pdfFile), error: errorMsg });
      console.error(`Failed: ${path.basename(pdfFile)} - ${errorMsg}`);
    }
  }

  // Print summary
  console.log('\n' + '='.repeat(60));
  console.log('CONVERSION SUMMARY');
  console.log('='.repeat(60));
  console.log(`Total PDFs found: ${pdfFiles.length}`);
  console.log(`Successfully converted: ${results.converted.length}`);
  console.log(`Skipped (already exist): ${results.skipped.length}`);
  console.log(`Failed: ${results.failed.length}`);

  if (results.failed.length > 0) {
    console.log('\nFailed conversions:');
    results.failed.forEach(f => console.log(`  - ${f.file}: ${f.error}`));
  }
}
```

### Results Tracking

```typescript
interface BatchResults {
  converted: string[];  // Successfully converted file names
  skipped: string[];    // Skipped (already existed)
  failed: {             // Failed conversions
    file: string;
    error: string;
  }[];
}
```

---

## Path Handling

### Default Path Transformation

The system transforms paths from source to target automatically:

```
Source: references/01-papers/pdf-originals/Abowd1992.pdf
Target: references/01-papers/markdown/Abowd1992.md
```

**Logic**:
```typescript
mdPath = pdfFile
  .replace('/pdf-originals/', '/markdown/')
  .replace('.pdf', '.md');
```

### Image Path Calculation

Images are saved to a subdirectory named after the PDF:

```
Input:  references/01-papers/pdf-originals/Abowd1992.pdf
Images: references/01-papers/markdown/images/Abowd1992/
        ├── image_0.png
        ├── image_1.png
        └── image_2.png
```

**Logic**:
```typescript
const imageDir = path.join(
  path.dirname(mdPath),
  'images',
  path.basename(pdfPath, '.pdf')
);
```

### Custom Paths

With `--target` flag, outputs go to flat directory:

```bash
npm run convert:pdf-to-md -- --source ./pdfs --target ./output

# All markdown files in ./output/
# ./output/file1.md
# ./output/file2.md
```

---

## NPM Scripts

### package.json Configuration

```json
{
  "scripts": {
    "convert:pdf-to-md": "tsx scripts/convert-pdf-to-markdown.ts",
    "convert:pdf-to-md:marker": "tsx scripts/convert-pdf-to-markdown.ts --use-marker",
    "convert:pdf-to-md:compare": "tsx scripts/convert-pdf-to-markdown.ts --compare",
    "test:marker": "tsx scripts/test-marker-conversion.ts",
    "setup:marker": "cd scripts/python-converters && ../../venv/bin/pip install -r requirements.txt",
    "verify": "tsx scripts/verify-downloads.ts"
  }
}
```

### Script Descriptions

| Script | Purpose | Duration |
|--------|---------|----------|
| `convert:pdf-to-md` | Basic unpdf conversion | Fast (~0.1s/page) |
| `convert:pdf-to-md:marker` | ML-powered Marker conversion | Medium (~0.3s/page) |
| `convert:pdf-to-md:compare` | Run both, select best | Slow (both methods) |
| `test:marker` | Test Marker on known garbled PDFs | ~2-5 minutes |
| `setup:marker` | Install/reinstall Python dependencies | ~2 minutes |
| `verify` | Validate downloaded PDFs | Fast |

### Running with Arguments

```bash
# Pass arguments after --
npm run convert:pdf-to-md -- --overwrite --source ./pdfs

# Multiple arguments
npm run convert:pdf-to-md:marker -- -f -s ./input -t ./output
```

---

## Extending the System

### Adding a New Conversion Method

1. **Create conversion function**:

```typescript
async function convertWithNewMethod(pdfPath: string, mdPath: string): Promise<void> {
  // Your conversion logic
  const result = await newMethodConvert(pdfPath);

  // Quality assessment
  const quality = assessQuality(result);

  // Generate markdown with header
  const markdown = generateMarkdownWithMetadata(result, pdfPath, quality);

  await writeFile(mdPath, markdown, 'utf-8');
}
```

2. **Add to hybrid function**:

```typescript
async function convertPdfToMarkdownHybrid(pdfPath, mdPath, options) {
  if (options.useNewMethod) {
    try {
      await convertWithNewMethod(pdfPath, mdPath);
      return;
    } catch (error) {
      console.log('New method failed, trying next...');
    }
  }
  // ... existing fallback chain
}
```

3. **Add CLI flag**:

```typescript
const options: ConversionOptions = {
  // ... existing
  useNewMethod: args.includes('--new-method')
};
```

4. **Add NPM script**:

```json
{
  "scripts": {
    "convert:pdf-to-md:new": "tsx scripts/convert-pdf-to-markdown.ts --new-method"
  }
}
```

### Adding Custom Post-Processing

```typescript
// In convertWithMarker or convertPdfToMarkdown:

const markdown = `# ${title}
...
${content}
`;

// Add custom post-processing
const processed = await postProcess(markdown, {
  generateTOC: true,
  addCrossReferences: true,
  validateLinks: true
});

await writeFile(mdPath, processed, 'utf-8');
```

### Custom Quality Rules

```typescript
// Extend quality-checker.ts
interface ExtendedQualityMetrics extends QualityMetrics {
  hasEquations: boolean;
  hasTables: boolean;
  imageCount: number;
}

function assessExtendedQuality(text: string): ExtendedQualityMetrics {
  const base = assessQuality(text);

  return {
    ...base,
    hasEquations: /\$.*\$/.test(text),
    hasTables: /\|.*\|.*\|/.test(text),
    imageCount: (text.match(/!\[.*\]\(.*\)/g) || []).length
  };
}
```

---

## Related Documentation

- [01-architecture.md](./01-architecture.md) - System architecture
- [02-quality-assessment.md](./02-quality-assessment.md) - Quality scoring
- [05-batch-processing.md](./05-batch-processing.md) - Shell scripts
- [07-quick-reference.md](./07-quick-reference.md) - Quick commands

---

*TypeScript orchestration documented from: `convert-pdf-to-markdown.ts`*
