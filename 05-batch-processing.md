# Batch Processing and Shell Scripts

**Document Type**: Operations Guide
**Source Files**:
- `/books/concept-models-core-to-good-design/scripts/batch-convert-papers.sh`
- `/books/jtbd-books/prompts/conversion-commands.sh`
**Last Updated**: 2025-12-04

---

## Table of Contents

1. [Overview](#overview)
2. [Batch Convert Papers Script](#batch-convert-papers-script)
3. [JTBD Conversion Commands Script](#jtbd-conversion-commands-script)
4. [Progress Tracking](#progress-tracking)
5. [Error Recovery](#error-recovery)
6. [Time Estimates](#time-estimates)
7. [Best Practices](#best-practices)

---

## Overview

The system includes **two shell scripts** for batch PDF conversion:

| Script | Location | Purpose |
|--------|----------|---------|
| `batch-convert-papers.sh` | concept-models | Convert 10 academic papers |
| `conversion-commands.sh` | jtbd-books | Convert 6 JTBD books |

### When to Use Shell Scripts vs NPM

| Use Shell Scripts When | Use NPM Scripts When |
|------------------------|----------------------|
| Converting entire collection | Converting single files |
| Need progress tracking | Quick one-off conversion |
| Complex multi-step workflow | Using TypeScript features |
| Cleanup/post-processing needed | Integrating with other TS code |

---

## Batch Convert Papers Script

**File**: `/books/concept-models-core-to-good-design/scripts/batch-convert-papers.sh`

### Purpose

Batch convert 10 academic papers from the Concept Models bibliography using Marker CLI directly.

### Script Overview

```bash
#!/usr/bin/env bash

# Batch convert all papers with Marker
# Converts PDFs to markdown using marker_single and copies to final location

set -e  # Exit on error

BASE_DIR="/Users/standard/work/grouphug-story-cli/docs/concept-models-core-to-good-design"
PDF_DIR="$BASE_DIR/references/01-papers/pdf-originals"
OUTPUT_DIR="$BASE_DIR/references/01-papers/markdown"
MARKER_CMD="$BASE_DIR/venv/bin/marker_single"
CONVERSION_RESULTS="$BASE_DIR/venv/lib/python3.11/site-packages/conversion_results"

# Papers to convert
PAPERS=(
    "Abowd1992_GivingUndoAttention"
    "Constantine2002_ProcessAgility"
    "Geertz1973_ThickDescription"
    "Johnson1989_XeroxStar"
    "Krasner1988_MVC"
    "Myers1989_UITools"
    "Nardi1996_StudyingContext"
    "Reenskaug1979_MVC"
    "Robinson2015_ConceptualModeling"
    "Staggers1993_MentalModels"
)

echo "Starting batch conversion of ${#PAPERS[@]} papers..."
echo ""

for paper in "${PAPERS[@]}"; do
    echo "Converting: $paper"

    # Run marker_single
    "$MARKER_CMD" "$PDF_DIR/${paper}.pdf" --output_format markdown

    # Check if conversion succeeded
    if [ -f "$CONVERSION_RESULTS/${paper}/${paper}.md" ]; then
        # Copy to final location (overwrite existing)
        cp "$CONVERSION_RESULTS/${paper}/${paper}.md" "$OUTPUT_DIR/${paper}.md"
        echo "  ✓ Converted and saved to $OUTPUT_DIR/${paper}.md"

        # Also copy metadata if exists
        if [ -f "$CONVERSION_RESULTS/${paper}/${paper}_meta.json" ]; then
            cp "$CONVERSION_RESULTS/${paper}/${paper}_meta.json" "$OUTPUT_DIR/${paper}_meta.json"
        fi

        # Clean up conversion results to save space
        rm -rf "$CONVERSION_RESULTS/${paper}"
    else
        echo "  ✗ Conversion failed for $paper"
    fi

    echo ""
done

echo "Batch conversion complete!"
echo ""
echo "Converted papers saved to: $OUTPUT_DIR"
```

### Key Features

1. **Hardcoded paper list**: Known good papers for the collection
2. **Direct Marker CLI**: Bypasses TypeScript layer for simplicity
3. **Result copying**: Moves from Marker's output location to project structure
4. **Cleanup**: Removes temporary conversion directories
5. **Metadata preservation**: Copies JSON metadata alongside markdown

### Running the Script

```bash
cd /books/concept-models-core-to-good-design

# Make executable (one time)
chmod +x scripts/batch-convert-papers.sh

# Run
./scripts/batch-convert-papers.sh
```

### Expected Output

```
Starting batch conversion of 10 papers...

Converting: Abowd1992_GivingUndoAttention
  ✓ Converted and saved to .../markdown/Abowd1992_GivingUndoAttention.md

Converting: Constantine2002_ProcessAgility
  ✓ Converted and saved to .../markdown/Constantine2002_ProcessAgility.md

...

Batch conversion complete!

Converted papers saved to: .../references/01-papers/markdown
```

---

## JTBD Conversion Commands Script

**File**: `/books/jtbd-books/prompts/conversion-commands.sh`

### Purpose

Comprehensive script for converting 6 JTBD books with:
- Individual PDF conversion functions
- Environment verification
- Progress tracking
- Time estimation
- Summary generation

### Script Structure

```bash
#!/bin/bash

# JTBD PDF-to-Markdown Batch Conversion Script
# Usage:
#   ./conversion-commands.sh [all|test|<pdf-number>]

set -e  # Exit on error

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m' # No Color

# Configuration
SCRIPT_DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"
JTBD_DIR="$(dirname "$SCRIPT_DIR")"
PDF_DIR="$JTBD_DIR/pdfs"
MARKDOWN_DIR="$JTBD_DIR/markdown"
IMAGES_DIR="$JTBD_DIR/images"
METADATA_DIR="$JTBD_DIR/metadata"

# Conversion system location
CONVERSION_SYSTEM_DIR="/path/to/concept-models-core-to-good-design"

# Ensure directories exist
mkdir -p "$MARKDOWN_DIR" "$IMAGES_DIR" "$METADATA_DIR"
```

### Helper Functions

```bash
# Print formatted headers
print_header() {
    echo -e "${BLUE}===================================================${NC}"
    echo -e "${BLUE}$1${NC}"
    echo -e "${BLUE}===================================================${NC}"
}

print_success() { echo -e "${GREEN}✓ $1${NC}"; }
print_error() { echo -e "${RED}✗ $1${NC}"; }
print_info() { echo -e "${YELLOW}→ $1${NC}"; }

# Verify environment
verify_environment() {
    print_header "Verifying Environment"

    # Check Node.js
    if ! command -v node &> /dev/null; then
        print_error "Node.js not found. Please install Node.js 18+."
        exit 1
    fi
    print_success "Node.js $(node --version) found"

    # Check Python
    if ! command -v python3 &> /dev/null; then
        print_error "Python3 not found."
        exit 1
    fi
    print_success "Python $(python3 --version) found"
}
```

### Individual PDF Functions

```bash
# PDF 1: Competing Against Luck
convert_pdf1() {
    print_header "Converting PDF #1: Competing Against Luck (176 pages)"
    print_info "Author: Clayton M. Christensen"
    print_info "Method: Hybrid (unpdf → Marker if needed)"
    print_info "Expected time: 30-60 minutes"

    cd "$CONVERSION_SYSTEM_DIR"

    npm run convert:pdf-to-md:compare -- \
        --source "$PDF_DIR/competing-against-luck.pdf" \
        --target "$MARKDOWN_DIR/competing-against-luck.md" \
        --compare

    print_success "PDF #1 conversion completed"
}

# PDF 2: Demand-Side Sales Slides (graphics-heavy)
convert_pdf2() {
    print_header "Converting PDF #2: Demand-Side Sales Slides (54 pages)"
    print_info "Content: Presentation slides (graphics-heavy)"
    print_info "Method: Marker (ML-powered, image extraction)"

    npm run convert:pdf-to-md:marker -- \
        --source "$PDF_DIR/Demand-Side-Sales-Masterclass-Slides.pdf" \
        --target "$MARKDOWN_DIR/demand-side-sales-slides.md" \
        --use-marker

    print_success "PDF #2 conversion completed"
}

# PDF 6: What Customers Want (longest - 505 pages)
convert_pdf6() {
    print_header "Converting PDF #6: What Customers Want (505 pages)"
    print_info "Author: Anthony W. Ulwick"
    print_info "Note: This will take 90-150 minutes"

    read -p "Continue? (y/n) " -n 1 -r
    echo
    if [[ ! $REPLY =~ ^[Yy]$ ]]; then
        print_info "Skipping. Run later with: ./conversion-commands.sh 6"
        return
    fi

    npm run convert:pdf-to-md:compare -- \
        --source "$PDF_DIR/What Customers Want PDF.pdf" \
        --target "$MARKDOWN_DIR/what-customers-want.md"

    print_success "PDF #6 conversion completed"
}
```

### Batch All Function

```bash
convert_all() {
    print_header "JTBD Collection: Batch PDF-to-Markdown Conversion"
    print_info "Total PDFs: 6 | Total Pages: 1,036 | Estimated Time: 4-7 hours"

    read -p "Convert all 6 PDFs (4-7 hours)? (y/n) " -n 1 -r
    echo
    if [[ ! $REPLY =~ ^[Yy]$ ]]; then
        print_info "Cancelled. Run individual PDFs with: ./conversion-commands.sh <number>"
        exit 0
    fi

    START_TIME=$(date +%s)

    # Conversion order: small → medium → large
    convert_pdf5  # Job Map Worksheet (2 pages, <1 min)
    convert_pdf2  # Slides (54 pages, 15-30 min)
    convert_pdf1  # Competing Against Luck (176 pages, 30-60 min)
    convert_pdf3  # JTBD Book (201 pages, 30-60 min)
    convert_pdf4  # Bob Moesta (98 pages, 30-60 min)
    convert_pdf6  # What Customers Want (505 pages, 90-150 min)

    END_TIME=$(date +%s)
    DURATION=$((END_TIME - START_TIME))
    HOURS=$((DURATION / 3600))
    MINUTES=$(( (DURATION % 3600) / 60 ))

    print_header "Batch Conversion Complete!"
    print_success "Total time: ${HOURS}h ${MINUTES}m"
}
```

### Summary Generation

```bash
generate_summary() {
    print_header "Conversion Summary"

    echo "Converted Files:"
    for file in "$MARKDOWN_DIR"/*.md; do
        if [ -f "$file" ]; then
            SIZE=$(du -h "$file" | cut -f1)
            LINES=$(wc -l < "$file")
            BASENAME=$(basename "$file")
            echo "  ✓ $BASENAME ($SIZE, $LINES lines)"
        fi
    done

    echo ""
    echo "Image Directories:"
    for dir in "$IMAGES_DIR"/*; do
        if [ -d "$dir" ]; then
            COUNT=$(find "$dir" -type f | wc -l)
            BASENAME=$(basename "$dir")
            echo "  ✓ $BASENAME ($COUNT images)"
        fi
    done
}
```

### Main Entry Point

```bash
main() {
    check_conversion_system
    verify_environment

    COMMAND=${1:-help}

    case "$COMMAND" in
        all)     convert_all; generate_summary ;;
        test)    convert_test ;;
        1)       convert_pdf1 ;;
        2)       convert_pdf2 ;;
        3)       convert_pdf3 ;;
        4)       convert_pdf4 ;;
        5)       convert_pdf5 ;;
        6)       convert_pdf6 ;;
        summary) generate_summary ;;
        help|*)  show_help ;;
    esac
}

main "$@"
```

### Usage

```bash
# Show help
./conversion-commands.sh help

# Convert all PDFs
./conversion-commands.sh all

# Convert specific PDF
./conversion-commands.sh 1    # Competing Against Luck
./conversion-commands.sh 6    # What Customers Want

# Quick test
./conversion-commands.sh test

# Show summary
./conversion-commands.sh summary
```

---

## Progress Tracking

### Visual Indicators

Both scripts use visual indicators for status:

```bash
# Success
echo -e "${GREEN}✓ $message${NC}"    # Green checkmark

# Error
echo -e "${RED}✗ $message${NC}"      # Red X

# Info/Warning
echo -e "${YELLOW}→ $message${NC}"   # Yellow arrow
```

### Time Tracking

```bash
START_TIME=$(date +%s)
# ... do work ...
END_TIME=$(date +%s)

DURATION=$((END_TIME - START_TIME))
HOURS=$((DURATION / 3600))
MINUTES=$(( (DURATION % 3600) / 60 ))
SECONDS=$((DURATION % 60))

echo "Duration: ${HOURS}h ${MINUTES}m ${SECONDS}s"
```

### File-Based Progress

For long-running batches, track progress in a file:

```bash
PROGRESS_FILE="$SCRIPT_DIR/.conversion-progress"

# Before conversion
echo "$paper:started:$(date +%s)" >> "$PROGRESS_FILE"

# After conversion
echo "$paper:completed:$(date +%s)" >> "$PROGRESS_FILE"

# Check progress
cat "$PROGRESS_FILE" | grep "completed" | wc -l
```

---

## Error Recovery

### Exit on Error

```bash
set -e  # Exit immediately if a command exits with non-zero status
```

### Graceful Error Handling

```bash
convert_paper() {
    local paper=$1

    if ! "$MARKER_CMD" "$PDF_DIR/${paper}.pdf" --output_format markdown; then
        print_error "Marker failed for $paper"
        # Try fallback
        print_info "Attempting fallback conversion..."
        npm run convert:pdf-to-md -- --source "$PDF_DIR/${paper}.pdf"
    fi
}
```

### Checkpoint Recovery

For long batches, implement checkpoints:

```bash
COMPLETED_FILE="$SCRIPT_DIR/.completed-papers"

for paper in "${PAPERS[@]}"; do
    # Skip if already completed
    if grep -q "^${paper}$" "$COMPLETED_FILE" 2>/dev/null; then
        print_info "Skipping $paper (already completed)"
        continue
    fi

    # Convert
    convert_paper "$paper"

    # Mark as completed
    echo "$paper" >> "$COMPLETED_FILE"
done
```

### Retry Logic

```bash
MAX_RETRIES=3

convert_with_retry() {
    local paper=$1
    local attempt=1

    while [ $attempt -le $MAX_RETRIES ]; do
        print_info "Attempt $attempt/$MAX_RETRIES for $paper"

        if "$MARKER_CMD" "$PDF_DIR/${paper}.pdf" --output_format markdown; then
            return 0  # Success
        fi

        print_error "Attempt $attempt failed"
        ((attempt++))
        sleep 5  # Wait before retry
    done

    print_error "All $MAX_RETRIES attempts failed for $paper"
    return 1
}
```

---

## Time Estimates

### By PDF Size

| Pages | Method | Time Estimate |
|-------|--------|---------------|
| 1-10 | unpdf | < 5 seconds |
| 1-10 | Marker | 30-60 seconds |
| 10-50 | unpdf | 5-30 seconds |
| 10-50 | Marker | 1-5 minutes |
| 50-200 | unpdf | 30 seconds - 2 min |
| 50-200 | Marker | 5-30 minutes |
| 200-500 | Marker | 30-90 minutes |
| 500+ | Marker | 90+ minutes |

### JTBD Collection Estimates

| PDF | Pages | Method | Estimate |
|-----|-------|--------|----------|
| Job Map Worksheet | 2 | unpdf | < 1 min |
| Demand-Side Slides | 54 | Marker | 15-30 min |
| Competing Against Luck | 176 | Hybrid | 30-60 min |
| JTBD Book | 201 | Hybrid | 30-60 min |
| Jobs - Bob Moesta | 98 | Marker | 30-60 min |
| What Customers Want | 505 | Hybrid | 90-150 min |
| **TOTAL** | **1,036** | - | **4-7 hours** |

### First Run vs Subsequent

| Scenario | Additional Time |
|----------|-----------------|
| First run (download models) | +5-10 minutes |
| Subsequent runs | No overhead |
| Cold cache (models cleared) | +5-10 minutes |

---

## Best Practices

### 1. Always Verify Environment First

```bash
verify_environment() {
    command -v node &> /dev/null || { echo "Node.js not found"; exit 1; }
    command -v python3 &> /dev/null || { echo "Python not found"; exit 1; }
    [ -f "$MARKER_CMD" ] || { echo "Marker not found"; exit 1; }
}
```

### 2. Create Output Directories

```bash
mkdir -p "$MARKDOWN_DIR" "$IMAGES_DIR" "$METADATA_DIR"
```

### 3. Order by Size (Small First)

Convert smaller files first to:
- Verify system works
- Get quick wins
- Identify issues early

### 4. Interactive Prompts for Long Operations

```bash
if [ "$PAGES" -gt 200 ]; then
    read -p "This will take ~${ESTIMATE}. Continue? (y/n) " -n 1 -r
    [[ ! $REPLY =~ ^[Yy]$ ]] && return
fi
```

### 5. Clean Up Temporary Files

```bash
# Remove Marker's temp directories
rm -rf "$CONVERSION_RESULTS/${paper}"

# Or full cleanup
rm -rf /tmp/marker_*
```

### 6. Generate Summary After Batch

```bash
generate_summary() {
    echo "=== Conversion Summary ==="
    for file in "$OUTPUT_DIR"/*.md; do
        [ -f "$file" ] && echo "$(basename "$file"): $(wc -l < "$file") lines"
    done
}
```

---

## Related Documentation

- [01-architecture.md](./01-architecture.md) - System architecture
- [04-typescript-orchestration.md](./04-typescript-orchestration.md) - NPM scripts
- [07-quick-reference.md](./07-quick-reference.md) - Quick commands

---

*Batch processing documented from: `batch-convert-papers.sh`, `conversion-commands.sh`*
