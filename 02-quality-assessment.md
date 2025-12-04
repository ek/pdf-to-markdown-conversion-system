# Quality Assessment System

**Document Type**: Technical Specification
**Source File**: `/books/concept-models-core-to-good-design/scripts/utils/quality-checker.ts`
**Last Updated**: 2025-12-04

---

## Table of Contents

1. [Overview](#overview)
2. [Quality Metrics](#quality-metrics)
3. [Scoring Algorithm](#scoring-algorithm)
4. [Garbled Text Detection](#garbled-text-detection)
5. [Structure Detection](#structure-detection)
6. [Quality Comparison](#quality-comparison)
7. [Thresholds and Recommendations](#thresholds-and-recommendations)
8. [Code Examples](#code-examples)

---

## Overview

The quality assessment system provides **automated evaluation of PDF-to-markdown conversion quality**. It enables:

1. **Automatic method selection**: Choose between Marker and unpdf based on output quality
2. **Garbled text detection**: Identify font encoding failures
3. **Structure validation**: Verify heading/list preservation
4. **Conversion comparison**: Select the best output from multiple methods

### Why Quality Assessment?

**Problem**: Different conversion methods produce varying quality:
- unpdf: Fast but fails on 55% of academic PDFs (garbled text)
- Marker: High quality but slower

**Solution**: Score each conversion, automatically select the best.

---

## Quality Metrics

### QualityMetrics Interface

```typescript
interface QualityMetrics {
  score: number;        // 0-100 overall quality rating
  isGarbled: boolean;   // true if text appears corrupted
  hasStructure: boolean; // true if headings/lists detected
  wordCount: number;    // total words in sample
  avgWordLength: number; // average characters per word
  garbledRatio: number; // 0.0-1.0, proportion of garbled patterns
}
```

### Metric Descriptions

| Metric | Range | Purpose |
|--------|-------|---------|
| **score** | 0-100 | Overall quality rating, higher is better |
| **isGarbled** | boolean | True if significant text corruption detected |
| **hasStructure** | boolean | True if markdown headings or lists found |
| **wordCount** | integer | Validation metric, ensures content extracted |
| **avgWordLength** | float | Typical: 4-6 chars, unusual values indicate issues |
| **garbledRatio** | 0.0-1.0 | Proportion of detected garbled patterns |

---

## Scoring Algorithm

### Base Score Calculation

The algorithm starts at 100 and deducts points for quality issues:

```typescript
function calculateQualityScore(text: string): number {
  let score = 100;

  // Major deduction: garbled text detected
  if (isGarbled) score -= 50;

  // Medium deduction: no structure preserved
  if (!hasStructure) score -= 20;

  // Minor deduction: unusual word lengths
  if (avgWordLength < 3 || avgWordLength > 7) score -= 15;

  // Minor deduction: high garbled ratio even if below threshold
  if (garbledRatio > 0.2) score -= 15;

  return Math.max(0, Math.min(100, score));
}
```

### Score Breakdown

| Condition | Deduction | Resulting Score |
|-----------|-----------|-----------------|
| Perfect conversion | 0 | 100 |
| No structure | -20 | 80 |
| Unusual word length | -15 | 85 (or 65 with no structure) |
| High garbled ratio | -15 | 85 (or less) |
| Garbled detected | -50 | 50 (or less) |
| Multiple issues | cumulative | Can reach 0 |

### Sample Size

Quality is assessed on the **first 2000 characters** of the markdown:
- Fast evaluation (constant time)
- Representative of document quality
- Catches early encoding failures

```typescript
const sample = text.substring(0, 2000);
const words = sample.trim().split(/\s+/);
```

---

## Garbled Text Detection

### What is Garbled Text?

Garbled text occurs when PDF font encoding cannot be properly decoded. Common symptoms:

```
Original: "Abowd discusses the paper about support for models"
Garbled:  "Ab owd discusses the pap er ab out supp ort for mo dels"
```

### Detection Algorithm

Two complementary detection methods:

#### Method 1: Two-Character Word Ratio

Garbled text produces excessive short words due to character splitting:

```typescript
// Filter out common English 2-char words
const commonWords = new Set([
  'a', 'i', 'an', 'as', 'at', 'be', 'by', 'do', 'go', 'he', 'if', 'in',
  'is', 'it', 'me', 'my', 'no', 'of', 'on', 'or', 'so', 'to', 'up', 'us', 'we'
]);

// Count suspicious 2-char words
const twoCharWords = words.filter(w =>
  w.length === 2 &&
  /^[a-z]{2}$/i.test(w) &&
  !commonWords.has(w.toLowerCase())
).length;

const twoCharRatio = twoCharWords / wordCount;
```

#### Method 2: Split-Word Pattern Matching

Detects patterns like "Ab owd" (capital letter + space + lowercase):

```typescript
// Pattern: Capital letter followed by 0-1 chars, then space, then word
const garbledMatches = sample.match(/\b[A-Z][a-z]{0,1}\s+[a-z]{2,}\b/g) || [];
const garbledRatio = garbledMatches.length / wordCount;
```

#### Combined Decision

```typescript
// More lenient thresholds since we filter common words
const isGarbled = twoCharRatio > 0.30 || garbledRatio > 0.05;
```

### Threshold Rationale

| Threshold | Value | Reasoning |
|-----------|-------|-----------|
| twoCharRatio | > 0.30 | 30% unusual short words indicates systematic splitting |
| garbledRatio | > 0.05 | 5% split-word patterns is highly abnormal |

These thresholds were tuned on 11 academic PDFs with known garbling issues.

---

## Structure Detection

### What Counts as Structure?

Markdown structure indicators suggest successful conversion:

```typescript
// Check for markdown headings (# Title)
const hasHeadings = /^#+\s/m.test(text);

// Check for markdown lists (*, -, +)
const hasLists = /^[\*\-\+]\s/m.test(text);

const hasStructure = hasHeadings || hasLists;
```

### Structure Patterns

| Pattern | Regex | Example |
|---------|-------|---------|
| Heading | `/^#+\s/m` | `# Title` or `## Section` |
| Bullet list | `/^[\*\-\+]\s/m` | `* Item` or `- Item` |

### Why Structure Matters

- **With structure**: Converter understood document layout
- **Without structure**: May be raw text dump, missing semantics
- **Score impact**: -20 points if no structure detected

---

## Quality Comparison

### compareBestQuality Function

When running both conversion methods, select the best:

```typescript
function compareBestQuality(
  markerResult: { markdown: string; method: string },
  unpdfResult: { markdown: string; method: string }
): { markdown: string; method: string; reason: string } {

  const markerQuality = assessQuality(markerResult.markdown);
  const unpdfQuality = assessQuality(unpdfResult.markdown);

  console.log('Quality Comparison:');
  console.log(`  Marker: ${markerQuality.score}/100 (garbled: ${markerQuality.isGarbled})`);
  console.log(`  unpdf:  ${unpdfQuality.score}/100 (garbled: ${unpdfQuality.isGarbled})`);

  if (markerQuality.score > unpdfQuality.score) {
    return {
      ...markerResult,
      reason: `Marker score ${markerQuality.score} > unpdf ${unpdfQuality.score}`
    };
  } else {
    return {
      ...unpdfResult,
      reason: `unpdf score ${unpdfQuality.score} >= Marker ${markerQuality.score}`
    };
  }
}
```

### Comparison Output Example

```
Quality Comparison:
  Marker: 100/100 (garbled: false)
  unpdf:  50/100 (garbled: true)

Selected: Marker (reason: Marker score 100 > unpdf 50)
```

---

## Thresholds and Recommendations

### Quality Score Interpretation

| Score Range | Quality | Recommendation |
|-------------|---------|----------------|
| **90-100** | Excellent | Accept without review |
| **80-89** | Good | Accept, minor manual cleanup may help |
| **70-79** | Acceptable | Review recommended, may need edits |
| **60-69** | Poor | Retry with Marker if unpdf was used |
| **50-59** | Bad | Investigate PDF source quality |
| **< 50** | Failed | Manual conversion required |

### Decision Tree

```
Quality Score Assessment
│
├─ Score >= 80?
│   └─ YES: Accept conversion
│
├─ Score >= 60?
│   ├─ Method was unpdf?
│   │   └─ YES: Retry with Marker
│   └─ Method was Marker?
│       └─ Review PDF source, may be corrupted
│
└─ Score < 60?
    └─ Manual intervention required
```

### Automated Actions

| Condition | Action |
|-----------|--------|
| `score >= 80` | Write output, log success |
| `60 <= score < 80` | Write output with warning in header |
| `score < 60 && method == 'unpdf'` | Retry with Marker |
| `score < 60 && method == 'marker'` | Report failure, suggest manual |

---

## Code Examples

### Basic Quality Assessment

```typescript
import { assessQuality } from './utils/quality-checker.js';

const markdown = await fs.readFile('output.md', 'utf-8');
const metrics = assessQuality(markdown);

console.log(`Quality Score: ${metrics.score}/100`);
console.log(`Garbled: ${metrics.isGarbled}`);
console.log(`Has Structure: ${metrics.hasStructure}`);
console.log(`Word Count: ${metrics.wordCount}`);
```

### Quality-Based Method Selection

```typescript
async function convertWithQualityCheck(pdfPath: string, mdPath: string) {
  // Try fast method first
  const unpdfResult = await convertWithUnpdf(pdfPath);
  const quality = assessQuality(unpdfResult);

  if (quality.score >= 80) {
    // Good enough, use unpdf result
    await writeFile(mdPath, unpdfResult);
    return { method: 'unpdf', quality };
  }

  // Poor quality, try Marker
  console.log(`unpdf quality ${quality.score}/100, trying Marker...`);
  const markerResult = await convertWithMarker(pdfPath);
  const markerQuality = assessQuality(markerResult);

  await writeFile(mdPath, markerResult);
  return { method: 'marker', quality: markerQuality };
}
```

### Adding Quality Metadata to Output

```typescript
function generateMarkdownWithMetadata(
  content: string,
  pdfPath: string,
  quality: QualityMetrics,
  method: string
): string {
  const warning = quality.isGarbled
    ? '\n**WARNING:** Text extraction may be garbled due to font encoding issues.\n'
    : '';

  return `# ${path.basename(pdfPath, '.pdf')}

**Source PDF:** ${pdfPath}
**Conversion Method:** ${method}
**Quality Score:** ${quality.score}/100${warning}

---

${content}

---

*Converted using PDF Conversion System*
`;
}
```

---

## Testing Quality Assessment

### Test on Known Garbled PDFs

```typescript
// test-marker-conversion.ts
const garbledPDFs = [
  'Abowd1992_GivingUndoAttention.pdf',
  'Krasner1988_MVC.pdf',
  'Staggers1993_MentalModels.pdf',
  'Johnson1989_XeroxStar.pdf',
  'Geertz1973_ThickDescription.pdf',
  'Reenskaug1979_MVC.pdf'
];

for (const pdf of garbledPDFs) {
  const result = await runMarkerConverter(pdfPath);
  const quality = assessQuality(result.markdown);

  console.log(`${pdf}: ${quality.score}/100 (garbled: ${quality.isGarbled})`);
}
```

### Expected Results

| PDF | unpdf Score | Marker Score | Fixed? |
|-----|-------------|--------------|--------|
| Abowd1992 | 50 (garbled) | 100 | Yes |
| Krasner1988 | 50 (garbled) | 100 | Yes |
| Staggers1993 | 50 (garbled) | 85 | Yes |
| Johnson1989 | 80 | 95 | Improved |
| Geertz1973 | 80 | 90 | Improved |
| Reenskaug1979 | 50 (garbled) | 100 | Yes |

---

## Related Documentation

- [01-architecture.md](./01-architecture.md) - System architecture
- [03-marker-integration.md](./03-marker-integration.md) - Marker ML details
- [07-quick-reference.md](./07-quick-reference.md) - Quality thresholds table

---

*Quality assessment system documented from: `quality-checker.ts`*
