# Variant Strategies

How to create 5 visually distinct component registries from the same JSON structure.

---

## Core Principle

The JSON UITree defines **structure** (what components exist and their hierarchy).
The component registry defines **appearance** (how each component looks).

Same JSON + Different Registries = Visual Variants

---

## The 5 Variants

### Variant A: Minimal

**Philosophy:** Less is more. Maximum breathing room, subtle visual cues.

**Characteristics:**
- Generous padding: 16-24px on cards, 12-16px on smaller elements
- Subtle borders: 1px, very low contrast (gray-200 on white)
- No shadows or box-shadow: none
- Muted colors: grays for structure, single accent for actions
- Typography: lighter weights (400-500), ample line-height
- Whitespace as a design element

**Tailwind Example:**
```tsx
Card: ({ element, children }) => (
  <div className="p-6 border border-gray-200 rounded-lg">
    {element.props.title && (
      <h3 className="text-base font-medium text-gray-700 mb-4">
        {element.props.title}
      </h3>
    )}
    {children}
  </div>
)
```

**When it works best:**
- Content-heavy interfaces
- Reading-focused UIs
- Luxury/premium brands
- When users need focus

---

### Variant B: Dense

**Philosophy:** Information density. Show more, scroll less.

**Characteristics:**
- Compact padding: 8-12px on cards, 4-8px on smaller elements
- Tighter spacing between elements
- Smaller text sizes: 13-14px base, 11-12px captions
- Reduced margins and gaps
- Tables preferred over cards for data
- Multi-column layouts where possible

**Tailwind Example:**
```tsx
Card: ({ element, children }) => (
  <div className="p-3 border border-gray-300 rounded">
    {element.props.title && (
      <h3 className="text-sm font-semibold text-gray-900 mb-2">
        {element.props.title}
      </h3>
    )}
    {children}
  </div>
)

Metric: ({ element }) => (
  <div className="flex items-baseline justify-between py-1">
    <span className="text-xs text-gray-600">{element.props.label}</span>
    <span className="text-sm font-semibold tabular-nums">
      {formatValue(value, element.props.format)}
    </span>
  </div>
)
```

**When it works best:**
- Data-heavy dashboards
- Power user tools
- Developer-focused UIs
- Limited screen real estate

---

### Variant C: Elevated

**Philosophy:** Depth and hierarchy through elevation. Cards float above surface.

**Characteristics:**
- Shadows for depth: shadow-sm to shadow-lg
- Layered appearance: background surfaces at different z-levels
- Subtle gradients on backgrounds or accents
- Refined borders: often replaced by shadows
- More weight in typography: 500-600 for emphasis
- Hover states that lift elements (shadow-lg on hover)

**Tailwind Example:**
```tsx
Card: ({ element, children }) => (
  <div className="p-5 bg-white rounded-xl shadow-md hover:shadow-lg transition-shadow">
    {element.props.title && (
      <h3 className="text-lg font-semibold text-gray-900 mb-3">
        {element.props.title}
      </h3>
    )}
    {children}
  </div>
)

Button: ({ element }) => (
  <button className="px-4 py-2 bg-gradient-to-b from-blue-500 to-blue-600 text-white font-medium rounded-lg shadow-sm hover:shadow-md hover:from-blue-600 hover:to-blue-700 transition-all">
    {element.props.label}
  </button>
)
```

**When it works best:**
- Marketing dashboards
- Consumer-facing products
- When hierarchy is complex
- Premium/polished feel needed

---

### Variant D: Flat

**Philosophy:** Bold simplicity. No shadows, high contrast, sharp edges.

**Characteristics:**
- No shadows: box-shadow: none everywhere
- Sharp or minimal radius: rounded-none or rounded-sm
- Bold, solid colors: saturated fills, no gradients
- High contrast: dark text on light, or inverted sections
- Strong borders when used: 2px, high contrast
- Typography: bolder weights, tighter tracking

**Tailwind Example:**
```tsx
Card: ({ element, children }) => (
  <div className="p-4 bg-gray-50 border-2 border-gray-900">
    {element.props.title && (
      <h3 className="text-base font-bold text-gray-900 uppercase tracking-wide mb-3">
        {element.props.title}
      </h3>
    )}
    {children}
  </div>
)

Button: ({ element }) => (
  <button className="px-5 py-2.5 bg-gray-900 text-white font-bold uppercase tracking-wider hover:bg-gray-800 transition-colors">
    {element.props.label}
  </button>
)

Badge: ({ element }) => (
  <span className="px-2 py-1 bg-yellow-400 text-yellow-900 text-xs font-bold uppercase">
    {element.props.text}
  </span>
)
```

**When it works best:**
- Bold brand identities
- Modern/trendy products
- When standing out matters
- Developer tools (CLI aesthetic)

---

### Variant E: Expressive

**Philosophy:** Reflects the user's stated brand direction from the interview.

**Adaptation Rules:**

**If user selected "Playful":**
- Warmer colors (amber, orange, pink accents)
- More rounded corners (rounded-xl, rounded-2xl)
- Larger, friendlier typography
- Subtle animations and micro-interactions
- Emojis or icons as visual accents

**If user selected "Premium":**
- Refined details (subtle gradients, precise spacing)
- Elegant typography (lighter weights, more letter-spacing)
- Muted, sophisticated color palette
- Subtle hover animations
- High-quality shadows

**If user selected "Minimal":**
- Even more stripped down than Variant A
- Monochromatic or very limited palette
- Maximum whitespace
- Near-invisible UI chrome

**If user selected "Utilitarian":**
- Function over form
- System fonts, default sizes
- No decorative elements
- High information density
- Clear labeling over visual hierarchy

**Tailwind Example (Playful):**
```tsx
Card: ({ element, children }) => (
  <div className="p-5 bg-gradient-to-br from-orange-50 to-amber-50 rounded-2xl border border-orange-200">
    {element.props.title && (
      <h3 className="text-lg font-semibold text-orange-900 mb-3">
        {element.props.title}
      </h3>
    )}
    {children}
  </div>
)

Button: ({ element }) => (
  <button className="px-5 py-2.5 bg-orange-500 text-white font-semibold rounded-full hover:bg-orange-600 hover:scale-105 transition-all">
    {element.props.label}
  </button>
)
```

---

## Design Token Variations

### Spacing Scales

| Variant | Base | Small | Large | Card Padding |
|---------|------|-------|-------|--------------|
| A: Minimal | 16px | 8px | 24px | 24px |
| B: Dense | 8px | 4px | 12px | 12px |
| C: Elevated | 12px | 6px | 20px | 20px |
| D: Flat | 12px | 8px | 16px | 16px |
| E: Expressive | varies | varies | varies | varies |

### Border Radius

| Variant | Small | Default | Large |
|---------|-------|---------|-------|
| A: Minimal | 4px | 8px | 12px |
| B: Dense | 2px | 4px | 6px |
| C: Elevated | 8px | 12px | 16px |
| D: Flat | 0px | 2px | 4px |
| E: Expressive | varies by brand |

### Shadow Strategies

| Variant | Card | Hover | Button |
|---------|------|-------|--------|
| A: Minimal | none | none | none |
| B: Dense | none | none | none |
| C: Elevated | shadow-md | shadow-lg | shadow-sm |
| D: Flat | none | none | none |
| E: Expressive | varies |

### Color Intensity

| Variant | Primary | Backgrounds | Borders |
|---------|---------|-------------|---------|
| A: Minimal | Muted (blue-500) | White/gray-50 | gray-200 |
| B: Dense | Saturated (blue-600) | White | gray-300 |
| C: Elevated | Rich (blue-600) | White + gray surfaces | gray-200 |
| D: Flat | Bold (blue-700) | White + solid sections | gray-900 |
| E: Expressive | Brand-specific |

---

## Implementation Checklist

For EACH variant, ensure you implement:

### All Catalog Components
Every component in the catalog needs an implementation. Don't skip any.

### All Component States
- Default
- Hover (if interactive)
- Focus (keyboard navigation)
- Active/Pressed
- Disabled
- Loading (if applicable)
- Error (if applicable)

### Accessibility
- Color contrast: 4.5:1 for text, 3:1 for UI
- Focus rings: visible :focus-visible
- Touch targets: 44x44px minimum
- Semantic HTML: button for buttons, not div

### Responsive Behavior
- Mobile-first or desktop-first based on user context
- Breakpoint-appropriate padding/sizing
- Stack layouts on mobile, grid on desktop

---

## Common Patterns

### Card Pattern
```tsx
interface CardVariant {
  padding: string;      // p-3 | p-4 | p-5 | p-6
  border: string;       // border | border-2 | none
  borderColor: string;  // border-gray-200 | border-gray-900
  shadow: string;       // none | shadow-sm | shadow-md | shadow-lg
  radius: string;       // rounded | rounded-lg | rounded-xl | rounded-none
  background: string;   // bg-white | bg-gray-50 | gradient
}
```

### Button Pattern
```tsx
interface ButtonVariant {
  padding: string;      // px-3 py-1.5 | px-4 py-2 | px-5 py-2.5
  font: string;         // font-medium | font-semibold | font-bold
  case: string;         // normal-case | uppercase
  radius: string;       // rounded | rounded-lg | rounded-full | rounded-none
  shadow: string;       // none | shadow-sm | shadow-md
  transition: string;   // what animates on hover
}
```

### Metric Pattern
```tsx
interface MetricVariant {
  layout: string;       // flex-col | flex-row | inline
  labelSize: string;    // text-xs | text-sm
  valueSize: string;    // text-xl | text-2xl | text-3xl
  spacing: string;      // space-y-1 | space-y-2 | gap-2
  trend: string;        // how trend indicator appears
}
```

---

## Synthesis Guidelines

When users want to combine elements from multiple variants:

1. **Identify the dominant variant** - Which one has the overall feel they want?
2. **List specific elements to borrow** - "A's spacing, C's shadows"
3. **Check for conflicts** - Dense spacing + elevated shadows may clash
4. **Create coherent hybrid** - Adjust borrowed elements to fit dominant style
5. **Test visual harmony** - Ensure combined elements don't fight each other

**Example Synthesis:**
User says: "I like Variant A's clean feel but want Variant C's card shadows"

Result: Keep A's spacing and typography, add C's shadow-md to cards only, increase A's border-radius slightly to complement shadows.

---

## Dark Mode Implementation

When user indicates dark mode is required (from Phase 3 interview), apply these patterns to ALL variants.

### Color Mapping Strategy

| Light Mode | Dark Mode |
|------------|-----------|
| `bg-white` | `bg-gray-900` or `bg-slate-900` |
| `bg-gray-50` | `bg-gray-800` |
| `bg-gray-100` | `bg-gray-700` |
| `text-gray-900` | `text-gray-100` |
| `text-gray-700` | `text-gray-300` |
| `text-gray-500` | `text-gray-400` |
| `border-gray-200` | `border-gray-700` |
| `border-gray-300` | `border-gray-600` |

### Implementation Pattern

Use Tailwind's `dark:` variant for automatic switching:

```tsx
Card: ({ element, children }) => (
  <div className="p-6 bg-white dark:bg-gray-900 border border-gray-200 dark:border-gray-700 rounded-lg">
    {element.props.title && (
      <h3 className="text-lg font-medium text-gray-900 dark:text-gray-100 mb-4">
        {element.props.title}
      </h3>
    )}
    {children}
  </div>
)

Button: ({ element }) => (
  <button className="px-4 py-2 bg-blue-600 dark:bg-blue-500 text-white font-medium rounded-lg hover:bg-blue-700 dark:hover:bg-blue-600 transition-colors">
    {element.props.label}
  </button>
)

Metric: ({ element }) => (
  <div className="space-y-1">
    <p className="text-sm text-gray-500 dark:text-gray-400">{element.props.label}</p>
    <p className="text-2xl font-semibold text-gray-900 dark:text-white">
      {formatValue(value, element.props.format)}
    </p>
  </div>
)
```

### Variant-Specific Dark Mode Adjustments

**Variant A (Minimal) - Dark:**
- Subtle borders become even more subtle: `dark:border-gray-800`
- Maintain generous whitespace
- Use `dark:bg-gray-950` for deepest backgrounds

**Variant B (Dense) - Dark:**
- Higher contrast borders for clarity: `dark:border-gray-600`
- Slightly lighter text: `dark:text-gray-200` for readability in compact layouts

**Variant C (Elevated) - Dark:**
- Shadows need adjustment: `dark:shadow-black/20` or `dark:shadow-2xl`
- Consider subtle glow effects: `dark:shadow-blue-500/10`
- Gradients: `dark:from-gray-800 dark:to-gray-900`

**Variant D (Flat) - Dark:**
- Bold colors may need desaturation for dark mode
- Use `dark:bg-gray-800` sections instead of `dark:bg-gray-900` for contrast
- Borders: `dark:border-gray-100` (inverted for bold look)

**Variant E (Expressive) - Dark:**
- Follow brand's dark mode palette if defined
- Warm palettes: shift to deeper tones (orange-500 → orange-400 in dark)
- Cool palettes: can be slightly more saturated in dark mode

### Dark Mode Toggle Component

Include in lab page for testing:

```tsx
const DarkModeToggle = () => {
  const [dark, setDark] = useState(false);

  useEffect(() => {
    document.documentElement.classList.toggle('dark', dark);
  }, [dark]);

  return (
    <button
      onClick={() => setDark(!dark)}
      className="px-3 py-1.5 text-sm font-medium rounded-md bg-gray-200 dark:bg-gray-700 text-gray-800 dark:text-gray-200"
    >
      {dark ? '☀️ Light' : '🌙 Dark'}
    </button>
  );
};
```

### CSS Variables Alternative

For projects not using Tailwind, use CSS custom properties:

```css
:root {
  --bg-primary: #ffffff;
  --bg-secondary: #f9fafb;
  --text-primary: #111827;
  --text-secondary: #6b7280;
  --border-color: #e5e7eb;
}

:root.dark {
  --bg-primary: #111827;
  --bg-secondary: #1f2937;
  --text-primary: #f9fafb;
  --text-secondary: #9ca3af;
  --border-color: #374151;
}
```

Then in registry:
```tsx
Card: ({ element, children }) => (
  <div style={{
    padding: '1.5rem',
    backgroundColor: 'var(--bg-primary)',
    border: '1px solid var(--border-color)',
    borderRadius: '0.5rem'
  }}>
    {children}
  </div>
)
```
