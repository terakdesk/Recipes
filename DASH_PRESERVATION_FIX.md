# Dash Preservation Fix - Import Analysis

## Problem
During recipe import and analysis, dashes (`-` or `--`) at the start of lines were being removed by the `strip_list_marker_prefix()` function. These dashes are user-added formatting markers that indicate:
- Single dash `-`: List items with bullet points
- Double dash `--`: Nested list items (indented level)

The dashes need to be preserved and saved to the database, then used during display for proper formatting.

## Solution
Created a new function `clean_image_alt_src_list_preserve_dashes()` that:

1. **Detects and preserves dashes** at the start of each line
2. **Cleans HTML tags and image references** from the remaining text
3. **Preserves spacing** between dashes and content
4. **Reconstructs lines** with dashes intact

### Key Changes

#### 1. New Function: `clean_image_alt_src_list_preserve_dashes()`
- Replaces `clean_image_alt_src_list()` for ingredients, method, notes, and details sections
- Preserves both `-` and `--` prefixes
- Handles HTML cleaning without removing dashes
- Example:
  - Input: `"- <b>Bold ingredient</b>"` 
  - Output: `"- Bold ingredient"` (dash and space preserved)

#### 2. Updated Function: `format_method_section()`
- Now properly handles lines that already have dashes
- For lines with `: ` (colon+space):
  - Splits into two lines (heading and content)
  - Adds dash to heading ONLY if one doesn't already exist
  - Format: `-heading:` (dash with no space after it, before the heading text)
  - Example:
    - Input: `"Brown the beef: Heat in a pan"`
    - Output: `["-Brown the beef:", "Heat in a pan"]`

#### 3. Updated Function: `import_text()`
- Now uses `clean_image_alt_src_list_preserve_dashes()` instead of `clean_image_alt_src_list()`
- Applied to: ingredients, method, notes, and details sections
- Preserves user-intentional dashes through the entire import→analyze→display pipeline

## Workflow
1. User enters recipe text with dash markers (e.g., `"- Base & Meat"` for a subtitle)
2. Analyze button clicked
3. `import_text()` processes the input:
   - `clean_image_alt_src_list_preserve_dashes()` removes HTML but keeps dashes
   - `format_method_section()` formats method section, preserving existing dashes
4. Import result page shows analysis with dashes intact
5. User can re-analyze or save (dashes are preserved throughout)
6. Database stores lines with dashes (e.g., `"- Base & Meat"`)
7. Display logic uses dashes to format subtitles and bullets properly

## Testing
Created `test_dash_preservation.py` with comprehensive test cases:
- 8 tests for `clean_image_alt_src_list_preserve_dashes()` - all pass
- 5 tests for `format_method_section()` - all pass

Test coverage includes:
- Single and double dashes
- Dashes with HTML content
- Lines without dashes
- Colon-based method formatting
- Existing dashes (should not be duplicated)

## Files Modified
- `app.py`: Added new function, updated `import_text()`, improved `format_method_section()`
- `test_dash_preservation.py`: Created comprehensive test suite
