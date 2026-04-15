# Design System Strategy: High-End Editorial Philosophy

## 1. Overview & Creative North Star
**Creative North Star: "The Neon Academy"**
This design system moves away from the sterile, corporate "SaaS" look and embraces the intellectual maximalism of a high-end editorial magazine. It treats philosophical discourse not as a static slide deck, but as a living, digital journal. We achieve this by breaking the "template" look—using intentional asymmetry, overlapping containers, and a high-contrast typography scale that prioritizes provocative "Display" text over standard layouts.

The experience is defined by the tension between the deep "Void" of the background (`#0e0e13`) and the hyper-saturated energy of the accent palette. It is a system designed to feel both ancient in its wisdom and futuristic in its execution.

## 2. Colors & Surface Logic

### The Palette
*   **Primary (Electric Blue):** `#61cdff` — Used for core intellectual threads and primary actions.
*   **Secondary (Hot Pink):** `#ff6c92` — Used for emotional emphasis and "rebel" philosophical counter-points.
*   **Tertiary (Neon Green):** `#8eff71` — Used for "Logic" gates, conclusions, and active status.
*   **The Void (Background):** `#0e0e13` — A deep, intentional black that provides the canvas for light.

### The "No-Line" Rule
Standard 1px solid borders for sectioning are strictly prohibited. Boundaries must be defined through:
1.  **Tonal Shifts:** Placing a `surface_container_high` card against a `surface_dim` background.
2.  **Negative Space:** Using the Spacing Scale to create "islands" of content.
3.  **Light as Border:** Using the transition between colors to define edges.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers of frosted glass.
*   **Level 0 (The Base):** `surface` (`#0e0e13`).
*   **Level 1 (The Section):** `surface_container_low`.
*   **Level 2 (The Card):** `surface_container_high` with 5% white opacity and `backdrop-blur`.
*   **Level 3 (The Interaction):** `surface_bright` or `primary_container` for items being hovered or active.

### Signature Textures
To add "soul," use subtle linear gradients (e.g., `primary` to `primary_dim`) for large CTAs. Never use a flat neon color for a large block; always introduce a 15% gradient shift to simulate a neon tube's natural light fall-off.

## 3. Typography: The Editorial Voice
We use **Be Vietnam Pro** exclusively. Its geometric yet humanist qualities allow it to scale from technical body text to aggressive, oversized display headers.

*   **Provocation (Display LG):** 3.5rem. Used for single-word philosophical concepts (e.g., "EXISTENCE"). Set with `-0.04em` letter spacing to feel tight and intentional.
*   **The Narrative (Headline MD):** 1.75rem. For slide titles and major section breaks.
*   **The Argument (Body LG):** 1rem. High readability for philosophical quotes.
*   **The Annotation (Label SM):** 0.6875rem. Used for citations, page numbers, and "meta" commentary.

**Editorial Style Tip:** Mix weights. Pair a `display-lg` (ExtraBold) concept with a `label-md` (Medium/All-Caps) sub-caption directly beneath it to create a "magazine masthead" feel.

## 4. Elevation & Depth

### The Layering Principle
Depth is achieved through **Tonal Layering**. Instead of drop shadows, use the surface-container tiers. 
*   Place a `surface_container_highest` element on top of `surface_container_low` to create an "inner-glow" lift.
*   Nesting is key: An inner "Glass" card should be slightly more opaque than its parent container to signify it is "closer" to the viewer.

### Ambient Shadows
When a floating effect is required (e.g., an active Modal), shadows must be:
*   **Extra-Diffused:** Blur radius of 40px+.
*   **Low-Opacity:** 6%–10% opacity.
*   **Tinted:** Use `primary` or `secondary` as the shadow color instead of black to mimic the glow of neon light on a dark surface.

### The "Ghost Border" Fallback
If a border is required for accessibility, use the **Ghost Border**: `outline_variant` at 15% opacity. It should feel like a suggestion of an edge, not a cage.

## 5. Components

### Glassmorphism Cards
The signature component of this system.
*   **Background:** `rgba(255, 255, 255, 0.05)`
*   **Blur:** `backdrop-filter: blur(12px);`
*   **Border:** 1px `rgba(255, 255, 255, 0.1)`
*   **Corner Radius:** `xl` (1.5rem) to soften the "Brutalist" typography.

### Kinetic Buttons
*   **Primary:** `primary` background with `on_primary` text. No border. On hover, apply a box-shadow glow using the `primary` color.
*   **Secondary:** `outline` border (Ghost Style) with `primary` text.
*   **Rounding:** `full` (pill shape) to contrast with the sharp edges of the editorial grid.

### Input Fields
*   **State:** Minimalist "Underline" style or a subtle `surface_container` block.
*   **Focus:** Transition the "Ghost Border" to a 100% opaque `secondary` (Hot Pink) to signal active thought.

### The "Socratic Quote" Component
A bespoke component for this presentation:
*   Large `secondary` color quotation marks.
*   `body-lg` text.
*   A `surface_container_lowest` vertical bar (4px) on the left to create a sense of structural grounding.

## 6. Do's and Don'ts

### Do
*   **Overlapping:** Let images or "Glass" cards partially overlap text. It creates depth and feels custom.
*   **Asymmetry:** Push content to the far left or right. Use "White Space" as a functional element.
*   **Smooth Motion:** Use `cubic-bezier(0.23, 1, 0.32, 1)` for all transitions (The "Standard" for premium feel).

### Don't
*   **Don't use 100% white text:** Use `on_surface` or `on_surface_variant` to prevent eye strain against the dark background.
*   **Don't use dividers:** Never use a horizontal line to separate content. Use a `32px` vertical spacer or a background color shift.
*   **Don't center everything:** Centered text is for templates. Use left-aligned "Editorial" grids to keep the Gen Z aesthetic authentic.
*   **Don't crowd the neon:** Use the neon colors (`primary`, `secondary`, `tertiary`) sparingly. If everything is neon, nothing is neon. Use them for "Light-points" in the dark.