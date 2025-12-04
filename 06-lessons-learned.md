# Lessons Learned and Recommendations

**Document Type**: Experience Report
**Last Updated**: 2025-12-04

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [The Problem We Solved](#the-problem-we-solved)
3. [What Worked Well](#what-worked-well)
4. [What Didn't Work](#what-didnt-work)
5. [Key Design Decisions](#key-design-decisions)
6. [Performance vs Quality Tradeoffs](#performance-vs-quality-tradeoffs)
7. [Recommendations for Similar Projects](#recommendations-for-similar-projects)
8. [Future Enhancement Ideas](#future-enhancement-ideas)

---

## Executive Summary

Building a PDF-to-markdown conversion system taught us:

**Key Insight**: Basic PDF parsers fail on 55% of academic papers due to font encoding issues. ML-powered extraction (Marker) achieves near-100% success but is slower.

**Solution**: Hybrid architecture that tries the best method first, falls back gracefully.

**Results**:
- 100% success rate (vs 45% with basic tools)
- 85-100/100 quality scores
- 11 academic papers, 6 books converted
- Reusable system for future collections

---

## The Problem We Solved

### Original Challenge

We needed to convert academic papers and books to markdown for knowledge extraction. Initial approach used `unpdf` (JavaScript library).

**Symptoms of Failure**:
```
Expected: "Abowd discusses the paper about support for models"
Actual:   "Ab owd discusses the pap er ab out supp ort for mo dels"
```

### Root Cause Analysis

**Why PDFs Fail**:
1. **Custom font encodings**: Academic publishers use non-standard fonts
2. **Embedded font subsets**: Only used characters are included, with custom mappings
3. **Character code remapping**: Font files define arbitrary character codes
4. **No standard text extraction**: PDF is a visual format, not a text format

**Why Basic Parsers Fail**:
- They read PDF text operators directly
- Assume standard encoding tables
- Cannot decode custom character mappings

**Why ML Works**:
- Treats PDF as an image
- Uses OCR-like visual recognition
- Understands document structure semantically
- Trained on millions of documents

### Impact

| Before (unpdf only) | After (Marker + unpdf) |
|---------------------|------------------------|
| 45% success (5/11) | 100% success (11/11) |
| 55% garbled text | 0% garbled text |
| ~60/100 quality | 85-100/100 quality |
| No images | Images extracted |
| No tables | Tables preserved |

---

## What Worked Well

### 1. Dual-Method Architecture

**Pattern**: Try best method first, fall back gracefully.

```typescript
async function convertHybrid(pdf, output) {
  try {
    await convertWithMarker(pdf, output);  // Best quality
  } catch {
    await convertWithUnpdf(pdf, output);   // Fast fallback
  }
}
```

**Benefits**:
- Never fails silently
- Maximizes quality when possible
- Maintains speed for simple PDFs
- Single API for users

### 2. Quality Scoring System

**Pattern**: Automated quality assessment enables smart decisions.

```typescript
const quality = assessQuality(markdown);
if (quality.score < 80 && method === 'unpdf') {
  retry with Marker;
}
```

**Benefits**:
- Objective quality measurement
- Automated method selection
- Warning flags in output
- Regression detection

### 3. Subprocess Isolation

**Pattern**: Python runs in isolated subprocess, not embedded.

```
TypeScript → spawn Python → JSON stdout → Parse result
```

**Benefits**:
- Clean dependency separation
- Easy debugging (run Python directly)
- No native module issues
- Version-independent

### 4. JSON Interface Contract

**Pattern**: Structured JSON for interprocess communication.

```json
{
  "success": true,
  "markdown": "...",
  "metadata": {...},
  "stats": {...}
}
```

**Benefits**:
- Human-readable debugging
- Type-safe with interfaces
- Extensible schema
- Language-agnostic

### 5. Comprehensive Documentation

**Pattern**: Document decisions and architecture alongside code.

**Files Created**:
- `marker-pdf-integration-plan.md` (1,500+ lines)
- `pdf-extraction-systems-report.md` (1,250+ lines)
- This documentation set

**Benefits**:
- Onboarding new developers
- Decision history preserved
- Troubleshooting guide
- Knowledge transfer

---

## What Didn't Work

### 1. Initial unpdf-Only Approach

**What We Tried**: Use `unpdf` JavaScript library for all PDFs.

**Why It Failed**: 55% of academic PDFs had custom font encodings.

**Lesson**: Don't assume PDFs are simple. Test on real documents early.

### 2. Detecting Garbled Text Post-Hoc

**What We Tried**: Convert first, detect garbling after.

**Issue**: Users saw warnings but still had bad output.

**Better Approach**: Quality-based method selection (convert with both, pick best).

### 3. Embedding Python in Node.js

**What We Considered**: Using node-python or similar bridges.

**Why We Didn't**:
- Native module complexity
- Version compatibility issues
- Harder to debug

**Better Approach**: Clean subprocess with JSON IPC.

### 4. GPU Assumption

**What We Tried**: Assume GPU available for Marker.

**Reality**: Many development machines don't have CUDA GPUs.

**Solution**: Default to CPU, auto-detect GPU, document requirements.

---

## Key Design Decisions

### Decision 1: Marker vs Alternatives

**Options Evaluated**:
| Tool | Quality | Speed | Verdict |
|------|---------|-------|---------|
| unpdf | 60/100 | Fast | Fallback only |
| pdf-parse | 55/100 | Fast | Worse than unpdf |
| pdfplumber | 65/100 | Fast | Tables good, text mediocre |
| pymupdf4llm | 75/100 | Fast | Good but not ML-powered |
| **Marker** | **95/100** | Medium | **Primary choice** |

**Decision**: Marker for quality, unpdf for fallback.

### Decision 2: Subprocess vs API

**Options**:
1. Python subprocess (chosen)
2. Local FastAPI server
3. Hosted Marker API

**Rationale**:
- Subprocess: Simple, no server management, works offline
- FastAPI: Good for high-volume, but overkill here
- Hosted API: Privacy concerns, costs, latency

### Decision 3: Hybrid vs Single Method

**Options**:
1. unpdf only (fast, low quality)
2. Marker only (slow, high quality)
3. Hybrid with fallback (chosen)

**Rationale**: Maximize quality while ensuring reliability.

### Decision 4: Quality Threshold (80/100)

**Why 80?**
- Below 80: Usually has noticeable issues
- Above 80: Generally acceptable with minor cleanup
- Tuned on 11 test PDFs

### Decision 5: 15-Minute Timeout

**Why 15 minutes?**
- Longest successful conversion: ~8 minutes (505-page PDF)
- Safety margin: 2x
- Prevents infinite hangs
- Configurable via environment variable

---

## Performance vs Quality Tradeoffs

### Speed vs Accuracy

| Approach | Speed | Quality | Use When |
|----------|-------|---------|----------|
| unpdf only | 0.1s/page | 60/100 | Speed critical, simple PDFs |
| Marker only | 0.3s/page | 95/100 | Quality critical |
| Hybrid (compare) | 0.4s/page | 95/100 | Best quality, have time |
| Hybrid (fallback) | 0.3s/page | 90/100 | Balance (default) |

### Resource Usage

| Mode | RAM | VRAM | Disk |
|------|-----|------|------|
| unpdf | ~100MB | None | None |
| Marker (CPU) | ~1GB | None | 1.35GB models |
| Marker (GPU) | ~1GB | 3-5GB | 1.35GB models |

### Recommendation by Scenario

| Scenario | Recommended Mode |
|----------|------------------|
| Single PDF, unknown quality | `--use-marker` (hybrid) |
| Batch, mixed PDFs | `--compare` (quality selection) |
| Batch, known simple PDFs | default (unpdf only) |
| Batch, known complex PDFs | `--use-marker` |
| Development/testing | default (fast iteration) |

---

## Recommendations for Similar Projects

### 1. Start with Real Test Data

Don't assume PDF quality. Test with actual target documents early.

```bash
# Test 5-10 representative PDFs before building
npm run test:marker
```

### 2. Build Quality Assessment First

Implement quality scoring before building conversion logic.

```typescript
// quality-checker.ts should be one of the first files
interface QualityMetrics {
  score: number;
  isGarbled: boolean;
  // ...
}
```

### 3. Design for Fallback

Plan for conversion failures from the start.

```typescript
// Always have a fallback path
try { await bestMethod(); }
catch { await fallbackMethod(); }
```

### 4. Isolate External Dependencies

Use subprocess or API calls, not embedded interpreters.

```typescript
// Good: spawn subprocess
spawn('python', ['script.py', arg1, arg2]);

// Avoid: embedded interpreter
require('python-shell').run(...)
```

### 5. Use Structured Output

JSON interfaces are easier to debug and extend.

```python
# Return structured data
print(json.dumps({
    'success': True,
    'data': result,
    'metadata': {...}
}))
```

### 6. Document Decisions

Write down why, not just what.

```markdown
## Decision: Use Marker over pymupdf4llm

**Options**: Marker (ML), pymupdf4llm (heuristic)
**Choice**: Marker
**Reason**: 20% higher quality on academic papers
**Trade-off**: 3x slower, requires Python
```

### 7. Test Edge Cases

Include known-problematic PDFs in test suite.

```typescript
const garbledPDFs = [
  'Abowd1992.pdf',      // Font encoding issues
  'Krasner1988.pdf',    // Custom fonts
  'Staggers1993.pdf',   // Complex layout
];
```

### 8. Plan for Long Operations

PDFs can take minutes to convert. Handle timeouts gracefully.

```typescript
const timeout = parseInt(process.env.MARKER_TIMEOUT || '900');
subprocess.run(cmd, { timeout });
```

---

## Future Enhancement Ideas

### Short-Term (1-2 weeks)

1. **Parallel Conversion**: Process multiple PDFs simultaneously
2. **Progress Callbacks**: Real-time conversion progress
3. **Incremental Conversion**: Resume interrupted batches
4. **Better Error Messages**: Specific guidance for common failures

### Medium-Term (1-2 months)

1. **LLM Enhancement**: Use GPT-4 Vision for difficult PDFs
2. **Table Enhancement**: Better markdown table generation
3. **Equation Support**: LaTeX extraction and rendering
4. **Citation Linking**: Extract and link references

### Long-Term (3+ months)

1. **Web UI**: Browser-based conversion interface
2. **API Service**: Hosted conversion as a service
3. **Custom Models**: Fine-tuned Marker models for specific domains
4. **Format Support**: DOCX, EPUB, HTML output options

### Integration Ideas

1. **Obsidian Export**: Direct vault integration
2. **Notion Sync**: API-based database import
3. **Zotero Integration**: Bibliography tool connector
4. **Git-Based Workflow**: Auto-commit converted files

---

## Key Numbers to Remember

| Metric | Value | Context |
|--------|-------|---------|
| **55%** | Basic parser failure rate | Why Marker is needed |
| **85-100** | Quality score range with Marker | Target quality |
| **80** | Quality threshold | Below = needs attention |
| **0.3s/page** | Marker conversion speed | CPU mode |
| **1.35GB** | Model cache size | First-run download |
| **15 min** | Default timeout | For large PDFs |
| **11 papers** | Test corpus size | Validation dataset |
| **100%** | Final success rate | With hybrid approach |

---

## Conclusion

Building a reliable PDF conversion system requires:

1. **Accepting complexity**: PDFs are harder than they look
2. **Layered approach**: Multiple methods for reliability
3. **Quality measurement**: Automated scoring enables automation
4. **Clean architecture**: Subprocess isolation works well
5. **Good documentation**: Essential for maintenance

The hybrid Marker + unpdf approach achieved our goals:
- 100% success rate on target documents
- High quality output (85-100/100)
- Reasonable performance (~0.3s/page)
- Maintainable architecture

---

## Related Documentation

- [01-architecture.md](./01-architecture.md) - System architecture
- [02-quality-assessment.md](./02-quality-assessment.md) - Quality scoring
- [03-marker-integration.md](./03-marker-integration.md) - Marker details
- [07-quick-reference.md](./07-quick-reference.md) - Quick commands

---

*Lessons learned from building and operating the PDF conversion system*
