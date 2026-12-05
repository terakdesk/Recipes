# Method Section Formatting Guide

## Overview

The Recipe application now supports enhanced formatting for method/instructions sections using a simple, intuitive syntax. This allows you to organize complex recipes with clear headings, subsections, and hierarchical indentation.

## Features

### 1. Colon-Delimited Headings (Primary Feature)

When you have text in the method section that starts with **word(s) followed by a colon and space**, it will automatically be converted to a formatted heading.

**Input:**
```
Preparation: Mix the flour and salt together
Add the eggs one by one
Cooking: Heat the oven to 180°C
Bake for 25 minutes
Cooling: Let rest for 10 minutes before serving
```

**Output:**
```
- Preparation
    Mix the flour and salt together
    Add the eggs one by one
- Cooking
    Heat the oven to 180°C
    Bake for 25 minutes
- Cooling
    Let rest for 10 minutes before serving
```

### 2. Deep Indentation with Double Dash (`--`)

For items that should be indented more deeply (sub-items under a heading) without creating a new heading, use the `--` prefix at the start of a line.

**Input:**
```
Preparation: Mix the ingredients
-- Add salt first
-- Then add pepper gradually
Add the eggs one by one
```

**Output:**
```
- Preparation
    Mix the ingredients
        Add salt first
        Then add pepper gradually
    Add the eggs one by one
```

## How It Works

### Analysis Process

When you use the **Analyze** button:

1. The text is parsed to identify ingredients, method, notes, and other sections
2. The method section is specifically processed for formatting
3. Lines starting with `word: ` (colon-delimited format) are:
   - Extracted as headings (displayed with bullet marker)
   - Followed by indentation of subsequent items until the next heading
4. Lines starting with `--` are preserved as deeply indented items
5. All items are stored in the database and displayed correctly when viewing recipes

### Display

- **Headings** (from colon format) appear with a bullet `-` prefix and in colored heading style
- **Regular items** after a heading are automatically indented
- **Deep indentation** (from `--` prefix) produces additional indentation beyond the normal heading indentation
- **Re-analysis** preserves your formatting through repeated analyze operations

## Usage Examples

### Example 1: Simple Recipe with Sections

```
Prep work: Gather all ingredients and wash vegetables
Cut vegetables into 2cm pieces
Cooking: Heat oil in a large pan
Add garlic and ginger for 1 minute
Combine all vegetables and stir-fry for 10 minutes
Finishing: Add soy sauce and sesame oil
Serve immediately with rice
```

Result:
- **Prep work**
  - Gather all ingredients and wash vegetables
  - Cut vegetables into 2cm pieces
- **Cooking**
  - Heat oil in a large pan
  - Add garlic and ginger for 1 minute
  - Combine all vegetables and stir-fry for 10 minutes
- **Finishing**
  - Add soy sauce and sesame oil
  - Serve immediately with rice

### Example 2: Complex Instructions with Sub-steps

```
Dough preparation: Combine flour, salt, and water
Mix until a rough dough forms
Kneading: Knead by hand for 10 minutes
-- Push dough away with heel of hand
-- Fold it back over itself
-- Rotate and repeat
Let rest for 1 hour in a covered bowl
Shaping: Divide dough into 4 portions
-- Pat each portion into a ball
-- Press flat with your palm
Cooking: Heat cast iron skillet to high heat
Cook each flatbread for 2 minutes per side
```

### Example 3: Ingredients with Sub-groups

The colon format also works for ingredients if you use the Analyze button with ingredient sections:

```
Ingredients:
Wet ingredients: 2 cups milk, 3 eggs
Dry ingredients: 2 cups flour, 1 tsp salt
Flavorings: 1 tsp vanilla, 2 tsp cinnamon
```

## Technical Details

### How Formatting is Applied

1. **Input Processing** (`format_method_section` function)
   - Scans each method line for `word: ` pattern at the start
   - Converts matches to `<h4>- heading</h4>` format for internal storage
   - Preserves `--` prefix for deeper indentation

2. **Display Processing** (`format_display_lines` function)
   - Recognizes `<h4>- heading</h4>` tags and converts to heading objects
   - Marks following items as indented until next heading
   - Recognizes `--` prefix and marks items as deeper indentation

3. **HTML Rendering** (recipe.html template)
   - Displays heading items with `<h4>` styling and bullet marker
   - Applies CSS indentation to regular items following headings
   - Uses `.indented-item` CSS class for visual indentation

### Storage Format

The method items are stored in the database in a list format:
```json
[
  "Initial step without heading",
  "<h4>- Heading Name</h4>",
  "Item under heading",
  "-- Deeper indented item",
  "Another item under same heading"
]
```

This format is:
- **Durable**: Survives re-analysis and re-saves
- **Flexible**: Each item is independent, allowing easy editing
- **Compatible**: Works with existing recipe display system

## Tips and Best Practices

1. **Use meaningful section names**: "Preparation:", "Cooking:", "Assembly:" work well
2. **Keep the colon immediately after words**: `Preparation: ` (good), `Preparation : ` (may not work)
3. **One action per line**: Each line in method is one item, easier to edit and read
4. **Sub-sections with `--`**: Use for detailed steps or grouped items
5. **Mix heading and non-heading lines**: Not every line needs a heading
6. **Re-analyze frequently**: The system handles re-analysis seamlessly

## Limitations

- Headings must start at the beginning of a line (after whitespace trimming)
- The colon pattern only applies to method sections (not ingredients, notes, or details)
- Existing HTML formatting in source text may interfere (usually not an issue)
- Maximum nesting level is 2 (headings + deep indentation), which covers most recipes

## Examples of Non-Working Patterns

```
✗ Preparation (no colon)       → Won't create heading
✗ This mentions preparation:   → Colon not at start
✗ PREPARATION: ALL CAPS       → Works! Pattern is case-insensitive
✓ prep work: Details here      → Works! Multiple words before colon
✗ word:no space after colon    → Won't match pattern
✓ Word: With space after       → Perfect! This is the pattern
```

## Editing Previously Analyzed Recipes

When you edit a recipe that has this formatting:

1. The **Edit** form shows raw method items (with HTML tags and `--` prefixes)
2. You can modify individual items
3. Click **Analyze** to re-run the analysis and reformatting
4. The system preserves the headings and indentation through the cycle

Example in edit form:
```
<h4>- Preparation</h4>
Mix flour and salt
-- Add salt first
-- Then add pepper
```

After re-analyze, it displays the same way.

## Questions or Issues?

If formatting isn't working as expected:
1. Check that the colon is immediately after words: `word: ` not `word :`
2. Ensure there's a space after the colon: `word: content` not `word:content`
3. Verify the pattern is only at the line start (after whitespace)
4. Click Analyze again to trigger re-processing
5. When editing, preserve the exact format (including HTML tags and dashes)

## Implementation Details

**Files Modified:**
- `app.py`: Added `format_method_section()` function and updated `format_display_lines()`
- `static/css/readability.css`: Added `.method-item-indent` class for styling
- `templates/recipe.html`: Already had support for heading/indentation display

**Key Functions:**
- `format_method_section(method_items)`: Post-process method items for colon-delimited headings
- `format_display_lines(lines, strip_method_numbers)`: Convert formatted items to display objects
- `import_text()` route: Applies formatting when Analyzing text

**Backward Compatibility:**
- Existing recipes without this formatting work unchanged
- Recipes can be edited and re-analyzed without losing content
- The `--` and `:` patterns don't interfere with normal recipe text
