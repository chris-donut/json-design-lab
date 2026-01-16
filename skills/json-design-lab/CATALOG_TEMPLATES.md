# Catalog Templates

Starter catalogs for common UI domains. Use these as foundations when users don't have an existing json-render catalog.

---

## Dashboard Catalog

Best for: Analytics dashboards, admin panels, monitoring UIs

```typescript
import { createCatalog } from "@json-render/core";
import { z } from "zod";

export const dashboardCatalog = createCatalog({
  name: "dashboard",
  components: {
    // Layout
    Card: {
      props: z.object({
        title: z.string().nullable(),
        description: z.string().nullable(),
        padding: z.enum(["sm", "md", "lg"]).nullable(),
      }),
      hasChildren: true,
      description: "Card container with optional title",
    },

    Grid: {
      props: z.object({
        columns: z.number().min(1).max(4).nullable(),
        gap: z.enum(["sm", "md", "lg"]).nullable(),
      }),
      hasChildren: true,
      description: "Responsive grid layout",
    },

    Stack: {
      props: z.object({
        direction: z.enum(["horizontal", "vertical"]).nullable(),
        gap: z.enum(["sm", "md", "lg"]).nullable(),
        align: z.enum(["start", "center", "end", "stretch"]).nullable(),
      }),
      hasChildren: true,
      description: "Flex stack layout",
    },

    // Data Display
    Metric: {
      props: z.object({
        label: z.string(),
        valuePath: z.string(),
        format: z.enum(["number", "currency", "percent"]).nullable(),
        trend: z.enum(["up", "down", "neutral"]).nullable(),
        trendValue: z.string().nullable(),
      }),
      description: "KPI metric with optional trend",
    },

    Chart: {
      props: z.object({
        type: z.enum(["bar", "line", "pie", "area"]),
        dataPath: z.string(),
        title: z.string().nullable(),
        height: z.number().nullable(),
      }),
      description: "Data visualization chart",
    },

    Table: {
      props: z.object({
        dataPath: z.string(),
        columns: z.array(
          z.object({
            key: z.string(),
            label: z.string(),
            format: z.enum(["text", "currency", "date", "badge"]).nullable(),
          })
        ),
      }),
      description: "Data table with columns",
    },

    // Interactive
    Button: {
      props: z.object({
        label: z.string(),
        variant: z.enum(["primary", "secondary", "danger", "ghost"]).nullable(),
        size: z.enum(["sm", "md", "lg"]).nullable(),
        action: z.string(),
      }),
      description: "Action button",
    },

    Select: {
      props: z.object({
        label: z.string().nullable(),
        bindPath: z.string(),
        options: z.array(z.object({ value: z.string(), label: z.string() })),
      }),
      description: "Dropdown select",
    },

    DatePicker: {
      props: z.object({
        label: z.string().nullable(),
        bindPath: z.string(),
      }),
      description: "Date picker input",
    },

    // Typography
    Heading: {
      props: z.object({
        text: z.string(),
        level: z.enum(["h1", "h2", "h3", "h4"]).nullable(),
      }),
      description: "Section heading",
    },

    Text: {
      props: z.object({
        content: z.string(),
        variant: z.enum(["body", "caption", "label"]).nullable(),
      }),
      description: "Text paragraph",
    },

    // Status
    Badge: {
      props: z.object({
        text: z.string(),
        variant: z.enum(["default", "success", "warning", "danger"]).nullable(),
      }),
      description: "Status badge",
    },

    Alert: {
      props: z.object({
        type: z.enum(["info", "success", "warning", "error"]),
        title: z.string(),
        message: z.string().nullable(),
      }),
      description: "Alert banner",
    },
  },
  actions: {
    export_report: { description: "Export to PDF" },
    refresh_data: { description: "Refresh all data" },
    apply_filter: { description: "Apply filters" },
  },
});
```

---

## Forms Catalog

Best for: Settings pages, signup flows, data entry

```typescript
import { createCatalog } from "@json-render/core";
import { z } from "zod";

export const formsCatalog = createCatalog({
  name: "forms",
  components: {
    // Layout
    Form: {
      props: z.object({
        title: z.string().nullable(),
        description: z.string().nullable(),
      }),
      hasChildren: true,
      description: "Form container",
    },

    Section: {
      props: z.object({
        title: z.string().nullable(),
        description: z.string().nullable(),
      }),
      hasChildren: true,
      description: "Form section grouping",
    },

    Row: {
      props: z.object({
        columns: z.number().min(1).max(3).nullable(),
      }),
      hasChildren: true,
      description: "Horizontal row of fields",
    },

    // Inputs
    TextField: {
      props: z.object({
        label: z.string(),
        bindPath: z.string(),
        placeholder: z.string().nullable(),
        type: z.enum(["text", "email", "password", "tel", "url"]).nullable(),
        required: z.boolean().nullable(),
        helpText: z.string().nullable(),
      }),
      description: "Text input field",
    },

    TextArea: {
      props: z.object({
        label: z.string(),
        bindPath: z.string(),
        placeholder: z.string().nullable(),
        rows: z.number().nullable(),
        required: z.boolean().nullable(),
      }),
      description: "Multi-line text input",
    },

    Select: {
      props: z.object({
        label: z.string(),
        bindPath: z.string(),
        options: z.array(z.object({ value: z.string(), label: z.string() })),
        placeholder: z.string().nullable(),
        required: z.boolean().nullable(),
      }),
      description: "Dropdown select",
    },

    Checkbox: {
      props: z.object({
        label: z.string(),
        bindPath: z.string(),
        description: z.string().nullable(),
      }),
      description: "Checkbox input",
    },

    Radio: {
      props: z.object({
        label: z.string(),
        bindPath: z.string(),
        options: z.array(z.object({ value: z.string(), label: z.string() })),
      }),
      description: "Radio button group",
    },

    Switch: {
      props: z.object({
        label: z.string(),
        bindPath: z.string(),
        description: z.string().nullable(),
      }),
      description: "Toggle switch",
    },

    DatePicker: {
      props: z.object({
        label: z.string(),
        bindPath: z.string(),
        required: z.boolean().nullable(),
      }),
      description: "Date picker",
    },

    FilePicker: {
      props: z.object({
        label: z.string(),
        bindPath: z.string(),
        accept: z.string().nullable(),
        multiple: z.boolean().nullable(),
      }),
      description: "File upload input",
    },

    // Actions
    Button: {
      props: z.object({
        label: z.string(),
        variant: z.enum(["primary", "secondary", "danger"]).nullable(),
        action: z.string(),
        type: z.enum(["button", "submit", "reset"]).nullable(),
      }),
      description: "Action button",
    },

    // Feedback
    Alert: {
      props: z.object({
        type: z.enum(["info", "success", "warning", "error"]),
        message: z.string(),
      }),
      description: "Inline alert message",
    },

    // Typography
    Heading: {
      props: z.object({
        text: z.string(),
        level: z.enum(["h1", "h2", "h3"]).nullable(),
      }),
      description: "Form heading",
    },

    Text: {
      props: z.object({
        content: z.string(),
        variant: z.enum(["body", "caption", "helper"]).nullable(),
      }),
      description: "Descriptive text",
    },
  },
  actions: {
    submit_form: { description: "Submit the form" },
    reset_form: { description: "Reset to defaults" },
    save_draft: { description: "Save as draft" },
    cancel: { description: "Cancel and go back" },
  },
});
```

---

## Ecommerce Catalog

Best for: Product pages, shopping carts, checkout flows

```typescript
import { createCatalog } from "@json-render/core";
import { z } from "zod";

export const ecommerceCatalog = createCatalog({
  name: "ecommerce",
  components: {
    // Layout
    Container: {
      props: z.object({
        maxWidth: z.enum(["sm", "md", "lg", "xl"]).nullable(),
      }),
      hasChildren: true,
      description: "Content container",
    },

    Grid: {
      props: z.object({
        columns: z.number().min(1).max(4).nullable(),
        gap: z.enum(["sm", "md", "lg"]).nullable(),
      }),
      hasChildren: true,
      description: "Product grid",
    },

    // Products
    ProductCard: {
      props: z.object({
        imagePath: z.string(),
        titlePath: z.string(),
        pricePath: z.string(),
        ratingPath: z.string().nullable(),
        badgeText: z.string().nullable(),
        action: z.string(),
      }),
      description: "Product card with image, title, price",
    },

    ProductImage: {
      props: z.object({
        srcPath: z.string(),
        altPath: z.string(),
        aspectRatio: z.enum(["square", "4:3", "16:9"]).nullable(),
      }),
      description: "Product image with aspect ratio",
    },

    Price: {
      props: z.object({
        valuePath: z.string(),
        originalPath: z.string().nullable(),
        currency: z.string().nullable(),
      }),
      description: "Price display with optional strikethrough",
    },

    Rating: {
      props: z.object({
        valuePath: z.string(),
        countPath: z.string().nullable(),
      }),
      description: "Star rating display",
    },

    // Cart
    CartItem: {
      props: z.object({
        imagePath: z.string(),
        titlePath: z.string(),
        pricePath: z.string(),
        quantityPath: z.string(),
      }),
      description: "Cart line item",
    },

    CartSummary: {
      props: z.object({
        subtotalPath: z.string(),
        taxPath: z.string().nullable(),
        shippingPath: z.string().nullable(),
        totalPath: z.string(),
      }),
      description: "Cart totals summary",
    },

    QuantitySelector: {
      props: z.object({
        bindPath: z.string(),
        min: z.number().nullable(),
        max: z.number().nullable(),
      }),
      description: "Quantity +/- selector",
    },

    // Actions
    Button: {
      props: z.object({
        label: z.string(),
        variant: z.enum(["primary", "secondary", "outline"]).nullable(),
        size: z.enum(["sm", "md", "lg"]).nullable(),
        action: z.string(),
        fullWidth: z.boolean().nullable(),
      }),
      description: "Action button",
    },

    // Status
    Badge: {
      props: z.object({
        text: z.string(),
        variant: z.enum(["sale", "new", "soldout", "limited"]).nullable(),
      }),
      description: "Product badge",
    },

    StockStatus: {
      props: z.object({
        inStockPath: z.string(),
        quantityPath: z.string().nullable(),
      }),
      description: "Stock availability indicator",
    },

    // Typography
    Heading: {
      props: z.object({
        text: z.string(),
        level: z.enum(["h1", "h2", "h3"]).nullable(),
      }),
      description: "Section heading",
    },

    Text: {
      props: z.object({
        content: z.string(),
        variant: z.enum(["body", "caption", "description"]).nullable(),
      }),
      description: "Text content",
    },
  },
  actions: {
    add_to_cart: { description: "Add item to cart" },
    remove_from_cart: { description: "Remove from cart" },
    update_quantity: { description: "Update item quantity" },
    proceed_checkout: { description: "Go to checkout" },
    apply_coupon: { description: "Apply discount code" },
  },
});
```

---

## Content Catalog

Best for: Blogs, documentation, content-heavy sites

```typescript
import { createCatalog } from "@json-render/core";
import { z } from "zod";

export const contentCatalog = createCatalog({
  name: "content",
  components: {
    // Layout
    Article: {
      props: z.object({
        maxWidth: z.enum(["prose", "wide"]).nullable(),
      }),
      hasChildren: true,
      description: "Article container with readable width",
    },

    Section: {
      props: z.object({
        id: z.string().nullable(),
      }),
      hasChildren: true,
      description: "Content section",
    },

    Sidebar: {
      props: z.object({
        position: z.enum(["left", "right"]).nullable(),
      }),
      hasChildren: true,
      description: "Sidebar layout",
    },

    // Typography
    Heading: {
      props: z.object({
        text: z.string(),
        level: z.enum(["h1", "h2", "h3", "h4"]).nullable(),
        id: z.string().nullable(),
      }),
      description: "Section heading with optional anchor",
    },

    Paragraph: {
      props: z.object({
        content: z.string(),
      }),
      description: "Text paragraph",
    },

    List: {
      props: z.object({
        type: z.enum(["bullet", "numbered", "check"]).nullable(),
        items: z.array(z.string()),
      }),
      description: "List of items",
    },

    Blockquote: {
      props: z.object({
        content: z.string(),
        author: z.string().nullable(),
        source: z.string().nullable(),
      }),
      description: "Quote block",
    },

    Code: {
      props: z.object({
        content: z.string(),
        language: z.string().nullable(),
        showLineNumbers: z.boolean().nullable(),
      }),
      description: "Code block with syntax highlighting",
    },

    // Media
    Image: {
      props: z.object({
        src: z.string(),
        alt: z.string(),
        caption: z.string().nullable(),
      }),
      description: "Image with optional caption",
    },

    Video: {
      props: z.object({
        src: z.string(),
        poster: z.string().nullable(),
      }),
      description: "Video player",
    },

    // Interactive
    Callout: {
      props: z.object({
        type: z.enum(["info", "warning", "tip", "note"]),
        title: z.string().nullable(),
        content: z.string(),
      }),
      description: "Callout/admonition box",
    },

    Accordion: {
      props: z.object({
        title: z.string(),
        defaultOpen: z.boolean().nullable(),
      }),
      hasChildren: true,
      description: "Collapsible section",
    },

    Tabs: {
      props: z.object({
        items: z.array(z.object({ label: z.string(), content: z.string() })),
      }),
      description: "Tabbed content",
    },

    // Navigation
    TableOfContents: {
      props: z.object({
        depth: z.number().min(1).max(3).nullable(),
      }),
      description: "Auto-generated TOC",
    },

    Link: {
      props: z.object({
        text: z.string(),
        href: z.string(),
        external: z.boolean().nullable(),
      }),
      description: "Hyperlink",
    },

    Button: {
      props: z.object({
        label: z.string(),
        action: z.string(),
        variant: z.enum(["primary", "secondary"]).nullable(),
      }),
      description: "Action button",
    },
  },
  actions: {
    copy_code: { description: "Copy code to clipboard" },
    share_article: { description: "Share article" },
    toggle_toc: { description: "Toggle table of contents" },
  },
});
```

---

## Usage Notes

1. **All props use `.nullable()` instead of `.optional()`** - required for OpenAI structured output
2. **hasChildren: true** enables nested components
3. **Actions define available user interactions** - you handle the actual implementation
4. **dataPath/bindPath props** bind to data in DataProvider - use paths like "/metrics/revenue"
