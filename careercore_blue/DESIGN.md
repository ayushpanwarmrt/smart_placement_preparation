# Design System Document: High-End Editorial Placement Portal

## 1. Overview & Creative North Star: "The Sovereign Professional"
This design system moves away from the "generic student dashboard" and adopts a "High-End Editorial" aesthetic. The Creative North Star, **"The Sovereign Professional,"** treats student data with the same gravitas as a McKinsey report or a Bloomberg terminal. 

To break the "template" look, we utilize **Intentional Asymmetry**—where large-scale `display-lg` typography sits offset against data-dense components. We replace rigid grid lines with **Tonal Architecture**, using varied surface depths to guide the eye. This creates a portal that feels less like a school tool and more like a premium career-entry platform.

---

## 2. Colors & Surface Philosophy
The palette is rooted in Authority Blue (`primary`) and Obsidian Deep (`on-background`). 

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders to define sections. Boundaries must be established through:
1.  **Background Shifts:** Placing a `surface-container-low` component on a `surface` background.
2.  **Tonal Transitions:** Using the hierarchy of containers to "step" the content depth.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers.
*   **Base Layer:** `surface` (#fcf9f8) - The infinite canvas.
*   **Secondary Layer:** `surface-container-low` (#f6f3f2) - Large content areas (e.g., Sidebar or Main Feed).
*   **Focus Layer:** `surface-container-lowest` (#ffffff) - Interactive cards or data modules.
*   **Nesting:** A `surface-container-highest` module should only be used inside a `surface-container-low` area to highlight urgent "Call to Action" items.

### The "Glass & Gradient" Rule
To inject "soul" into the professional blue:
*   **Signature Gradients:** Use a linear transition from `primary` (#003f87) to `primary-container` (#0056b3) at 135° for hero states and primary CTAs.
*   **Glassmorphism:** For floating navigation or modal overlays, use `surface` at 80% opacity with a `20px` backdrop-blur. This ensures the UI feels integrated and high-end.

---

## 3. Typography: The Editorial Voice
We utilize **Inter** for its mathematical precision and neutral "Swiss" feel.

*   **Display & Headline:** Use `display-lg` for "Placement Status" or "Greeting" headers. These should be set with `-0.02em` letter spacing to feel "tight" and authoritative.
*   **Title & Body:** `title-lg` is reserved for card headers. `body-md` is the workhorse for student data.
*   **Label Scale:** `label-sm` (#0.6875rem) should be set in All-Caps with `+0.05em` tracking when used for metadata (e.g., "DEADLINE," "APPLICATION ID").
*   **Hierarchy Note:** Always contrast a `display-sm` header with `body-sm` metadata nearby. The extreme jump in scale creates the "Editorial" look.

---

## 4. Elevation & Depth: Tonal Layering
Traditional drop shadows are largely replaced by **Tonal Lift**.

*   **The Layering Principle:** Depth is achieved by stacking. A `surface-container-lowest` card sitting on a `surface-container-low` background provides enough contrast to be "interactive" without a single line of code for shadows.
*   **Ambient Shadows:** When a card must "float" (e.g., a hover state), use a shadow tinted with `on-surface` (#1c1b1b) at 4% opacity, with a `32px` blur and `16px` Y-offset. It should feel like a soft glow, not a dark smudge.
*   **The "Ghost Border":** If a separator is required for accessibility, use `outline-variant` (#c2c6d4) at **15% opacity**. This creates a suggestion of a border that disappears into the background upon quick glance.

---

## 5. Components

### Buttons
*   **Primary:** Gradient of `primary` to `primary-container`. `md` roundedness (0.375rem). No border.
*   **Secondary:** `surface-container-highest` background with `on-surface` text.
*   **Tertiary:** Transparent background; `primary` text. Use for low-priority actions like "Cancel" or "View Less."

### Input Fields
*   **Style:** Abandon the 4-sided box. Use a `surface-container-high` background with a 2px bottom-accent of `outline` when focused. 
*   **Error State:** Use `error` (#ba1a1a) text and a `error-container` subtle background fill.

### Cards & Lists
*   **Rule:** **No Divider Lines.** 
*   **Lists:** Separate items using `12px` of vertical whitespace. On hover, change the background to `surface-container-high`.
*   **Cards:** Use `lg` (0.5rem) roundedness. Content should be padded with a generous `24px` to ensure the "Editorial" breathing room.

### Specialized Portal Components
*   **Placement Tracker:** A horizontal "stepper" using `surface-container-highest` for inactive steps and a `primary` glassmorphic glow for the active step.
*   **The "Resume Heatmap":** A data visualization module using `tertiary` (#722b00) to highlight "gap areas" in a student's profile—providing high-contrast urgency against the blue/black theme.

---

## 6. Do's and Don'ts

### Do:
*   **Do** use asymmetrical layouts. A 60/40 split for dashboard modules is more professional than a static 50/50.
*   **Do** embrace whitespace. If a section feels crowded, double the padding.
*   **Do** use `primary-fixed-dim` for subtle icons within colored containers to maintain legibility.

### Don't:
*   **Don't** use pure black (#000000) for text. Use `on-surface` (#1c1b1b) to maintain a premium, ink-on-paper feel.
*   **Don't** use standard "Warning Yellow." Use the `tertiary` palette (warm ochre/burnt orange) for a more sophisticated professional warning.
*   **Don't** use 100% opaque borders. They clutter the data-driven experience and make the portal look like a generic bootstrap site.