# Design System Strategy: Urban Editorial

## 1. Overview & Creative North Star
The Creative North Star for this design system is **"The Tactile Editorial."** 

We are moving away from the "app-like" rigidity of standard coffee shop interfaces and toward the sophisticated feel of a high-end lifestyle magazine. For the young urban professional, the digital experience must mirror the physical space: the smell of roasted beans, the grain of warm oak, and the cool touch of charcoal steel. 

We break the "template" look through **Intentional Asymmetry**. Instead of perfectly centered grids, we use the Spacing Scale (specifically `16` and `24` units) to create wide, luxurious gutters that allow high-quality food photography to "bleed" off the edges. Overlapping elements—such as a serif headline partially masking a high-contrast image of a sourdough loaf—create a sense of curated depth and architectural intent.

---

## 2. Colors & Surface Logic
The palette is rooted in the "Industrial Chic" aesthetic, using deep charcoals (`secondary`) and earthy terracotta (`primary`) balanced by a warm, paper-like foundation (`surface`).

### The "No-Line" Rule
**Explicit Instruction:** You are prohibited from using 1px solid borders to define sections. Structural boundaries must be achieved solely through background shifts. For example, a menu category section should use `surface-container-low` (#f5f3f0) to sit naturally against the `surface` (#fbf9f6) background. This creates an organic transition that feels like stacked stationery rather than a digital wireframe.

### Surface Hierarchy & Nesting
Treat the UI as a physical stack of materials. 
- **Base Level:** `surface` (#fbf9f6).
- **Secondary Content Blocks:** Use `surface-container` (#efeeeb) to group related items.
- **Interactive Layers:** Cards or Modals should utilize `surface-container-lowest` (#ffffff) to appear as though they are rising toward the light.

### Signature Textures & The "Glass" Rule
To elevate the "Industrial" feel, use **Glassmorphism** for floating navigation bars or snack-order overlays. Utilize `surface` colors at 80% opacity with a `20px` backdrop-blur. 
- **The Glow:** Apply a subtle linear gradient from `primary` (#914325) to `primary_container` (#b05b3b) on main Call-to-Actions. This mimics the rich, multi-tonal hue of a pulled espresso shot.

---

## 3. Typography
The typographic soul of this design system lies in the tension between the heritage of the serif and the utility of the sans-serif.

*   **Display & Headlines (Newsreader):** This bold, characterful serif carries the brand's voice. Use `display-lg` (3.5rem) for hero statements. It should feel authoritative, yet warm. 
*   **Body & Labels (Manrope):** The clean, geometric sans-serif handles the heavy lifting of menu descriptions and nutritional info. 
*   **Editorial Hierarchy:** Use `label-md` in all-caps with increased letter-spacing for "Overlines" (e.g., "SEASONAL SPECIAL") to create a sophisticated, curated look above `headline-sm` titles.

---

## 4. Elevation & Depth
We reject the heavy, muddy shadows of the early web. Depth is achieved through **Tonal Layering**.

*   **The Layering Principle:** Place a `surface-container-lowest` card on a `surface-container-low` background. This creates a "soft lift" that is felt rather than seen.
*   **Ambient Shadows:** If a floating element requires a shadow (like a floating action button for "Order Now"), use a shadow with a `24px` blur and `4%` opacity, tinted with the `on-surface` color (#1b1c1a). 
*   **The "Ghost Border" Fallback:** If accessibility requires a container boundary, use the `outline-variant` (#dbc1b9) at **15% opacity**. It should be a mere suggestion of a line, never a hard constraint.

---

## 5. Components

### Buttons
- **Primary:** Filled with the Terracotta gradient (`primary` to `primary_container`). Use `rounded-md` (0.375rem) to maintain a modern, architectural edge.
- **Secondary:** An "Outline" style using the Ghost Border rule (15% opacity `outline-variant`). No solid fills.
- **Tertiary:** Purely typographic using `label-md` in `primary` color, underlined only on hover.

### Cards & Lists
**Strict Rule:** No divider lines. Separate items in a list (like "Pastries") using the Spacing Scale `3` (1rem). Use a subtle background shift to `surface-container-high` on hover to indicate interactivity.

### Text Inputs
Minimalist "Industrial" style. A bottom-only border using `outline` (#88726c). When focused, the label (Manrope `label-sm`) floats upward and the border transitions to `primary`.

### Specialized Components: "The Mood Board"
- **Product Tiles:** Use an asymmetric aspect ratio (e.g., 4:5) for food photography. The text should overlap the bottom-left corner of the image, backed by a small Glassmorphism frost-effect.
- **The "Story" Component:** A horizontally scrolling section for "Behind the Brew" content, utilizing `tertiary_container` (#6e7563) to introduce the Sage Green accent.

---

## 6. Do's and Don'ts

### Do:
- **Do** use `20` and `24` spacing units to create "White Space as a Luxury." 
- **Do** allow typography to overlap image boundaries to create a layered, editorial feel.
- **Do** use the `tertiary` (Sage Green) tones for health-conscious or organic menu callouts.

### Don't:
- **Don't** use pure black (#000000). Always use `on-surface` (#1b1c1a) for text to maintain the "Charcoal" warmth.
- **Don't** use `rounded-full` for buttons or cards. It feels too "tech-startup" and ruins the "Industrial Chic" vibe. Stick to `rounded-sm` or `rounded-md`.
- **Don't** use standard dividers. If you feel the need for a line, try a `spacing-8` gap instead. Space is your separator.