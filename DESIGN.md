# Design System: High-End Editorial Travel Experience

## 1. Overview & Creative North Star
### The Creative North Star: "The Sacred Curator"
This design system moves beyond the transactional nature of travel booking to create a "Sacred Curator" experience. It blends the vibrant energy of Indian heritage with a sophisticated, editorial layout that feels like a premium travel magazine. 

To break the "template" look, we utilize **intentional asymmetry**—offsetting imagery and typography to create a rhythmic flow—and **layered depth**. By overlapping elements like floating search modules over expansive hero photography, we establish a sense of physical space and premium craftsmanship.

---

## 2. Colors
Our palette is rooted in the "Saffron & Cobalt" legacy, refined through Material Design 3 logic to ensure depth and accessibility.

*   **Primary (#ad2c00):** Represents the energy and warmth of the Indian sun. Used for high-intent actions and brand signatures.
*   **Secondary (#3e5e95):** The deep blue of heritage and trust. Used for grounding elements and navigation.
*   **Neutral Surface Hierarchy:** We use a "Tonal Shift" system to define structure.
*   **The "No-Line" Rule:** 1px solid borders are strictly prohibited for sectioning. Define boundaries using background shifts (e.g., a `surface-container-low` section sitting on a `surface` background).
*   **Surface Hierarchy & Nesting:** Use tiers (`lowest` to `highest`) to create depth. A `surface-container-lowest` card should sit atop a `surface-container-low` section to provide a soft, natural lift.
*   **The "Glass & Gradient" Rule:** Use `surface_variant` with a 60% opacity and 20px backdrop-blur for floating search modules. Apply a subtle linear gradient from `primary` to `primary_container` for hero CTAs to add "soul" and dimension.

---

## 3. Typography
We use **Plus Jakarta Sans** exclusively to maintain a modern, geometric clarity that feels premium.

*   **Display (Lg/Md/Sm):** Our editorial voice. Use these for destination names and emotional hooks. Letter-spacing should be set to `-0.02em` for a tighter, high-fashion look.
*   **Headline (Lg/Md):** Used for section titles. Ensure generous top margin (Spacing 16) to allow the content to breathe.
*   **Title & Body:** `title-md` for card headings; `body-md` for descriptions. The contrast between a bold `headline-lg` and a light `body-md` creates an authoritative hierarchy.
*   **Labels:** Small, all-caps with `+0.05em` letter spacing for "Limited Time" tags or secondary metadata.

---

## 4. Elevation & Depth
Depth in this system is a result of light and layering, not artificial outlines.

*   **The Layering Principle:** Place primary content on `surface-container-lowest`. Secondary content or "backstage" areas sit on `surface-container-high`. 
*   **Ambient Shadows:** For floating elements (like the booking bar), use a multi-layered shadow: `0px 12px 32px rgba(25, 28, 30, 0.06)`. The tint is derived from the `on-surface` color to feel like natural ambient light.
*   **The "Ghost Border":** If accessibility requires a stroke, use `outline-variant` at 15% opacity. Never use 100% opaque borders.
*   **Glassmorphism:** Navigation bars and sticky headers should use a blur effect over `surface` colors at 80% opacity, allowing destination photography to bleed through the UI subtly.

---

## 5. Components

### Buttons
*   **Primary (Booking Button):** `primary` background, `on-primary` text. `xl` (1.5rem) corner radius. Use the "Signature Texture" gradient for the main "Search Flights" action.
*   **Secondary:** `secondary_container` background with `on-secondary-container` text. Perfect for "View Details."

### Cards & Destination Tiles
*   **Style:** Forbid divider lines. Use `spacing-4` for internal padding and `spacing-6` for vertical separation.
*   **Imagery:** Use `lg` corner radius. Destination cards should feature a soft `surface-dim` overlay at the bottom to ensure `title-lg` text remains readable.

### Search Bars
*   **Floating Module:** A high-elevation container using `surface-container-lowest`. Use `glassmorphism` for the category toggles (Flights, Buses, etc.) with a `primary` indicator line that is 3px thick with rounded ends.

### Chips & Tags
*   **Action Chips:** Use `secondary_fixed` for a soft, premium background.
*   **Offer Tags:** `primary` background with an offset "starburst" or "floating circle" geometry to break the grid, as seen in "20% OFF" badges.

### Input Fields
*   **Visuals:** No bottom lines or boxes. Use a `surface-container-high` fill with an `outline-variant` ghost border (15%). Focus state transitions the border to a 2px `primary` stroke.

---

## 6. Do's and Don'ts

### Do:
*   **Do** use asymmetrical margins. For example, a destination title can be indented more than its description to create a "staircase" visual flow.
*   **Do** leverage high-quality destination photography as a UI element. Treat photos as "surfaces" that buttons can sit on.
*   **Do** use `spacing-12` or `spacing-16` between major sections to convey luxury and ease.

### Don't:
*   **Don't** use 1px solid black or grey dividers. Use white space or a subtle background color shift (e.g., `surface` to `surface-container-low`).
*   **Don't** use "default" drop shadows. If a card doesn't look elevated enough, increase the background contrast before adding a shadow.
*   **Don't** crowd the UI. If a screen feels busy, remove a background color or increase the padding scale by one tier.
*   **Don't** use pure black (#000000). Always use `on-surface` (#191c1e) for text to maintain a soft, premium legibility.