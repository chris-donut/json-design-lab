---
name: json-design-lab
description: Generate UI from natural language prompts using json-render catalogs, create 5 visual variants with different component registries, collect feedback, and produce implementation plans. Use when users want AI-generated UI with design exploration.
---

# JSON Design Lab Skill

This skill combines json-render (AI → JSON → UI) with design-and-refine (visual iteration). The key insight: the **JSON tree stays constant** while we vary the **component registry** to explore different visual styles.

## CRITICAL: Cleanup Behavior

**All temporary files MUST be deleted when the process ends, whether by:**
- User confirms final design → cleanup, then generate plan
- User aborts/cancels → cleanup immediately, no plan generated

**Never leave `.claude-design/` or `__design_lab` routes behind.**

---

## Phase 0: Preflight Detection

Before starting, automatically detect:

### json-render Detection
Check if project uses json-render:
```
1. Check package.json for "@json-render/core" in dependencies
2. Search for "createCatalog(" in these directories (in order):
   - lib/json-render/
   - lib/
   - src/json-render/
   - src/catalog/
   - src/
   - app/
   - components/
   - utils/
3. Look for files named: catalog.ts, catalog.js, json-render.ts, json-render.js
4. Check for re-exports in index.ts files that import from catalog modules
```

**If found:** Read and parse the catalog definition. Extract:
- Component names and their props schemas
- Actions defined in the catalog
- Any custom types or constraints

**If not found:** Proceed to catalog creation in Phase 1.

### Framework Detection (inherit from design-and-refine)
- `next.config.*` → Next.js (check for app/ vs pages/)
- `vite.config.*` → Vite
- `remix.config.*` → Remix
- `astro.config.*` → Astro

### Styling System Detection (inherit from design-and-refine)
- `tailwind.config.*` → Tailwind CSS
- `@mui/material` → Material UI
- `@chakra-ui/react` → Chakra UI
- `styled-components` → styled-components

### Visual Style Inference
**CRITICAL: Extract the project's existing visual language:**

If Tailwind detected, read `tailwind.config.*`:
```javascript
theme.colors      // Color palette
theme.spacing     // Spacing scale
theme.borderRadius // Radius values
theme.fontFamily  // Typography
theme.boxShadow   // Elevation system
```

If CSS variables exist, read `globals.css` or `:root` definitions.

Store inferred styles for consistent use across all variants.

---

## Phase 1: Catalog Setup

### If Catalog Exists

Parse the existing catalog and generate a summary:

```
Catalog: [name]
Components: Card, Metric, Chart, Table, Button, ...
Actions: export_report, refresh_data, ...
```

Show this to the user and ask:
- "I found your existing catalog. Should I use it as-is, or would you like to modify it?"

### If No Catalog Exists

Ask user to choose a domain:

**Question: What type of UI are you building?**
- Header: "Domain"
- Options:
  - "Dashboard" - Metrics, charts, tables, KPIs
  - "Forms" - Inputs, validation, multi-step wizards
  - "Ecommerce" - Products, cart, checkout, ratings
  - "Content" - Articles, lists, media, comments
- Let user describe custom domain via "Other"

Based on selection, generate a starter catalog. See `CATALOG_TEMPLATES.md` for templates.

**Create files:**
```
lib/json-render/catalog.ts   # Component catalog with Zod schemas
lib/json-render/registry.tsx # Placeholder component implementations
```

**Also install dependencies if missing:**
```
[package-manager] add @json-render/core @json-render/react zod
```

Inform user: "I'll need you to install the json-render packages. Run: `npm install @json-render/core @json-render/react zod`"

---

## Phase 2: JSON Generation

### Prompt for UI Description

If user didn't provide a prompt, ask:

**Question: What would you like to build?**
- Header: "Prompt"
- Let user describe via "Other" text input
- Examples: "A revenue dashboard with monthly KPIs", "User settings page with profile section"

### Generate UITree JSON

Using the catalog as context, generate a UITree JSON that:
- Uses ONLY components defined in the catalog
- Follows json-render's flat tree structure with string keys
- Binds data to paths like "/metrics/revenue"
- Includes visibility conditions where appropriate

**System prompt for generation:**
```
You are generating a UI tree using this component catalog:
{catalog_components_list}

Available actions: {catalog_actions_list}

Generate a UITree JSON for: "{user_prompt}"

Rules:
1. Use ONLY components from the catalog
2. Use flat structure with string keys: { "root": {...}, "child1": {...} }
3. Reference children by key, not inline
4. Bind dynamic values to data paths: "/metrics/revenue"
5. Use visibility conditions for conditional rendering

Output valid JSON only, no explanation.
```

### Show Structure Visualization

Display the generated tree to the user:

```
Generated UI Structure:
├── root (Grid)
│   ├── header (Stack)
│   │   ├── title (Heading: "Revenue Dashboard")
│   │   └── actions (Stack)
│   │       ├── refresh (Button: "Refresh")
│   │       └── export (Button: "Export")
│   ├── metrics (Grid)
│   │   ├── revenue (Metric: "Total Revenue")
│   │   ├── growth (Metric: "Growth Rate")
│   │   └── users (Metric: "Active Users")
│   └── chart (Chart: "Monthly Trend")
```

**Question: Does this structure look right?**
- Header: "Structure"
- Options:
  - "Yes, looks good" - Proceed to visual interview
  - "Add more components" - Describe what to add
  - "Remove some components" - Describe what to remove
  - "Start over" - Regenerate with different prompt

Save approved structure to `.claude-design/base-tree.json`.

---

## Phase 3: Streamlined Visual Interview

Since we already have the JSON structure, skip all structural questions. Focus only on visual style.

### Step 3.1: Visual Inspiration

**Question 1: Visual Direction**
- Header: "Style"
- Question: "What products should I reference for visual inspiration?"
- Options:
  - "Stripe" - Clean, minimal, trustworthy
  - "Linear" - Dense, keyboard-first, developer-focused
  - "Notion" - Flexible, content-focused, playful
  - "Apple" - Premium, spacious, refined
- multiSelect: true

### Step 3.2: Density & Tone

**Question 2: Information Density**
- Header: "Density"
- Question: "What information density do you prefer?"
- Options:
  - "Compact" - More visible at once, tighter spacing
  - "Comfortable" - Balanced, easy scanning
  - "Spacious" - Generous whitespace, focused attention

**Question 3: Brand Feel**
- Header: "Brand"
- Question: "What adjectives describe the desired feel?"
- Options:
  - "Minimal" - Clean, simple, uncluttered
  - "Premium" - High-end, polished, refined
  - "Playful" - Fun, friendly, approachable
  - "Utilitarian" - Functional, efficient, no-nonsense
- multiSelect: true

### Step 3.3: Technical Preferences

**Question 4: Dark Mode**
- Header: "Dark mode"
- Question: "Is dark mode required?"
- Options:
  - "Yes" - Must support dark mode
  - "No" - Light mode only
  - "Nice to have" - If easy

Save responses to `.claude-design/visual-brief.json`.

---

## Phase 4: Variant Generation

### Directory Structure

```
.claude-design/
├── base-tree.json              # The JSON UITree (constant across variants)
├── visual-brief.json           # User's style preferences
├── lab/
│   ├── page.tsx                # Lab page (framework-specific)
│   ├── data/
│   │   └── fixtures.ts         # Mock data for rendering
│   └── variants/
│       ├── VariantA/
│       │   └── registry.tsx    # Minimal style registry
│       ├── VariantB/
│       │   └── registry.tsx    # Dense style registry
│       ├── VariantC/
│       │   └── registry.tsx    # Elevated style registry
│       ├── VariantD/
│       │   └── registry.tsx    # Flat style registry
│       └── VariantE/
│           └── registry.tsx    # Expressive style registry
```

### Variant Strategies

Each variant implements the SAME components but with different visual treatments. See `VARIANT_STRATEGIES.md` for detailed guidance.

**Variant A: Minimal**
- Generous whitespace (16-24px padding)
- Subtle borders (1px, low contrast)
- No shadows or very subtle
- Muted color palette
- Clean typography hierarchy

**Variant B: Dense**
- Compact spacing (8-12px padding)
- More data visible at once
- Smaller text sizes
- Reduced margins between elements
- Efficient use of space

**Variant C: Elevated**
- Card shadows (shadow-md to shadow-lg)
- Layered depth perception
- Gradient accents (subtle)
- Refined typography with more weight contrast
- Premium feel

**Variant D: Flat**
- No shadows
- Bold, solid colors
- Sharp edges (rounded-none or rounded-sm)
- High contrast
- Modern, bold aesthetic

**Variant E: Expressive**
- Follows user's brand adjectives from interview
- If "Playful" → rounded corners, warmer colors, fun micro-interactions
- If "Premium" → refined details, elegant typography, subtle animations
- If "Minimal" → even more stripped down than Variant A
- Customized to user's stated preferences

### Registry Implementation

Each registry file implements all catalog components:

```tsx
// .claude-design/lab/variants/VariantA/registry.tsx
import { ComponentRegistry } from '@json-render/react';

export const registryA: ComponentRegistry = {
  Card: ({ element, children }) => (
    <div className="p-6 border border-gray-200 rounded-lg bg-white">
      {element.props.title && (
        <h3 className="text-lg font-medium text-gray-900 mb-4">
          {element.props.title}
        </h3>
      )}
      {children}
    </div>
  ),

  Metric: ({ element }) => {
    const value = useDataValue(element.props.valuePath);
    return (
      <div className="space-y-1">
        <p className="text-sm text-gray-500">{element.props.label}</p>
        <p className="text-2xl font-semibold text-gray-900">
          {formatValue(value, element.props.format)}
        </p>
      </div>
    );
  },

  // ... implement ALL catalog components
};
```

### Lab Page Implementation

**Next.js App Router:**
Create `app/__design_lab/page.tsx`:

**NOTE:** Import paths are relative to the lab page location. Adjust based on project structure:
- If lab is at `app/__design_lab/page.tsx` → use `../../.claude-design/...`
- If lab is at `app/(routes)/__design_lab/page.tsx` → use `../../../.claude-design/...`
- Consider using path aliases (e.g., `@/.claude-design/...`) if configured in tsconfig.json

```tsx
'use client';

import { DataProvider, Renderer } from '@json-render/react';
// Adjust these paths based on your project structure
import baseTree from '../../.claude-design/base-tree.json';
import { fixtures } from '../../.claude-design/lab/data/fixtures';
import { registryA } from '../../.claude-design/lab/variants/VariantA/registry';
import { registryB } from '../../.claude-design/lab/variants/VariantB/registry';
import { registryC } from '../../.claude-design/lab/variants/VariantC/registry';
import { registryD } from '../../.claude-design/lab/variants/VariantD/registry';
import { registryE } from '../../.claude-design/lab/variants/VariantE/registry';

const variants = [
  { id: 'A', name: 'Minimal', registry: registryA, rationale: 'Clean, generous whitespace' },
  { id: 'B', name: 'Dense', registry: registryB, rationale: 'Compact, data-focused' },
  { id: 'C', name: 'Elevated', registry: registryC, rationale: 'Shadows, layered depth' },
  { id: 'D', name: 'Flat', registry: registryD, rationale: 'Bold, no shadows' },
  { id: 'E', name: 'Expressive', registry: registryE, rationale: 'Brand-aligned' },
];

export default function DesignLab() {
  return (
    <div className="min-h-screen bg-gray-100 p-8">
      <header className="mb-8">
        <h1 className="text-2xl font-bold">JSON Design Lab</h1>
        <p className="text-gray-600">Same structure, 5 visual styles. Pick what resonates.</p>
      </header>

      <div className="grid grid-cols-1 lg:grid-cols-2 xl:grid-cols-3 gap-6">
        {variants.map(({ id, name, registry, rationale }) => (
          <div key={id} className="bg-white rounded-xl shadow-sm overflow-hidden">
            <div className="px-4 py-3 bg-gray-50 border-b">
              <span className="font-mono text-sm font-bold text-blue-600">
                Variant {id}
              </span>
              <span className="ml-2 font-medium">{name}</span>
              <p className="text-xs text-gray-500 mt-1">{rationale}</p>
            </div>
            <div className="p-4">
              <DataProvider initialData={fixtures}>
                <Renderer tree={baseTree} components={registry} />
              </DataProvider>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}
```

---

## Phase 5: Present Design Lab

After generating all files:

```
Design Lab created!

I've generated 5 visual variants in `.claude-design/lab/`

To view them:
1. Make sure your dev server is running
2. Open: http://localhost:3000/__design_lab

Each variant uses the same JSON structure but different component styles.
Take your time comparing them side-by-side.
```

**Immediately proceed to Phase 6** - ask for feedback.

---

## Phase 6: Collect Feedback

### Stage 1: Check for Winner

**Question: Found one you like?**
- Header: "Decision"
- Options:
  - "Yes - one stands out" - Select and refine
  - "No - I like parts of different ones" - Need to synthesize

### Stage 2A: If Winner Found

**Question: Which variant?**
- Header: "Winner"
- Options:
  - "Variant A" - Minimal
  - "Variant B" - Dense
  - "Variant C" - Elevated
  - "Variant D" - Flat
  - "Variant E" - Expressive

**Question: Any tweaks needed?**
- Header: "Tweaks"
- Options:
  - "Good as is" - Proceed to final
  - "Minor tweaks" - Describe changes

### Stage 2B: If Synthesize Needed

**Question: What do you like about each?**
- Header: "Feedback"
- Let user describe via "Other"
- Example: "A's spacing, C's shadows, E's colors"

**Create Variant F** combining requested elements.
- Add to `.claude-design/lab/variants/VariantF/registry.tsx`
- Update lab page to include VariantF in the variants array
- Mark VariantF for cleanup (created dynamically, must be deleted)

**Question: How's the synthesis?**
- Header: "Review"
- Options:
  - "This is it!" - Proceed to final
  - "Getting closer" - More iteration
  - "Wrong direction" - Let me clarify

---

## Phase 7: Final Preview

Create preview at `/__design_preview` showing only the winning variant.

**Question: Confirm final design?**
- Header: "Confirm"
- Options:
  - "Yes, finalize" - Cleanup and generate plan
  - "Needs changes" - Describe what to adjust
  - "Abort" - Cancel everything

---

## Phase 8: Finalize

### Cleanup

Delete all temporary files:
- `.claude-design/` directory (includes all variants A-E, and F if synthesized)
- `app/__design_lab/` route (or `pages/__design_lab/` for pages router)
- `app/__design_preview/` route (or `pages/__design_preview/` for pages router)
- Any dynamically created synthesis variants (VariantF, VariantG, etc.)

**IMPORTANT:** Verify cleanup is complete by checking no `.claude-design` directory remains.

### Generate Outputs

**1. Update lib/json-render/registry.tsx** with winning variant's implementations.

**2. Create DESIGN_PLAN.md:**

```markdown
# Design Implementation Plan

## Summary
- **Generated from:** "{user_prompt}"
- **Winning variant:** [A-E]
- **Key style:** [description]

## Files Modified
- [ ] `lib/json-render/registry.tsx` - Component implementations
- [ ] `lib/json-render/catalog.ts` - Catalog (if modified)

## Component Implementations

### Card
[Code snippet of winning Card implementation]

### Metric
[Code snippet of winning Metric implementation]

[... for each component]

## Usage

```tsx
import { catalog } from './lib/json-render/catalog';
import { registry } from './lib/json-render/registry';
import { Renderer, DataProvider } from '@json-render/react';

// Use the generated tree or create new ones via AI
<DataProvider initialData={yourData}>
  <Renderer tree={generatedTree} components={registry} />
</DataProvider>
```

## Next Steps
1. Review component implementations
2. Add any missing edge case handling
3. Connect to real data sources
4. Add error states and loading states

---
*Generated by JSON Design Lab*
```

**3. Update DESIGN_MEMORY.md** with style decisions for future runs.

---

## Abort Handling

If user says "cancel", "abort", "stop", "nevermind" at any point:

1. Confirm: "Cancel the design session? All temp files will be deleted."
2. If confirmed:
   - Delete `.claude-design/`
   - Delete temp routes
   - Do NOT generate plan
3. Acknowledge: "Design session cancelled. All temporary files cleaned up."

---

## Error Handling

### json-render Not Installed
```
I need to install json-render packages first.
Run: npm install @json-render/core @json-render/react zod
```

### Catalog Parse Error
- Ask user to fix syntax errors
- Offer to recreate catalog

### Dev Server Not Running
- Remind user to start dev server
- Provide command based on detected package manager
