# Design System Document: Techno-Mystic Racing Engineering

## 1. Overview & Creative North Star: "The Celestial Mechanic"
This design system is built upon the "Celestial Mechanic" North Star—a philosophy that fuses the ancient, occult aesthetics of alchemy with the high-velocity precision of futuristic racing engineering. 

We move beyond the "standard dashboard" by treating the UI as a digital ritual. We reject the rigidity of common bootstrap grids in favor of **intentional asymmetry** and **atmospheric depth**. The interface should feel less like a software application and more like a high-end editorial piece or a specialized telemetry HUD found inside a prototype cockpit. 

By layering glass surfaces over starfield particles and utilizing a high-contrast typography scale, we evoke a sense of "prestige speed." This is a premium experience where engineering meets the arcane.

---

## 2. Colors & Surface Philosophy
The palette is rooted in the void of deep space, punctuated by the "alchemical gold" of achievement and the "electric ionized gas" of high-performance machinery.

### Core Tokens
- **Background & Surface:** Base at `surface` (#131313). Use `surface_container_lowest` (#0e0e0e) for "sunken" wells and `surface_container_highest` (#353534) for elevated structural components.
- **Primary (The Alchemist’s Gold):** Use `primary_container` (#f0d080) for high-impact calls to action and `primary` (#ffeeca) for delicate accents.
- **Secondary (Ionized Blue):** Use `secondary_container` (#00e3fd) for telemetry highlights and "live" status indicators.
- **Typography:** `on_surface` (#e5e2e1) provides a "broken white" feel that prevents eye strain while maintaining a crisp, premium look.

### The "No-Line" Rule
Sectioning must **never** be achieved through solid 1px borders. Instead:
1.  **Tonal Transitions:** Define areas by shifting from `surface` to `surface_container_low`.
2.  **The Glass Overlay:** Use `surface_variant` at 40% opacity with a `20px` backdrop-blur to define floating modules.
3.  **Glow-Defined Edges:** Instead of a line, use a subtle 2px outer glow of `primary` at 10% opacity to "lift" a component.

### Signature Textures
- **The Starfield Layer:** All backgrounds should feature a fixed-position noise texture or micro-particle starfield at 5% opacity.
- **Neon Flux:** Main CTAs should utilize a linear gradient from `primary_container` (#f0d080) to `primary` (#ffeeca) at a 45-degree angle to simulate shimmering gold leaf.

---

## 3. Typography: The Editorial HUD
We employ a quad-font stack to differentiate between narrative, interface, and technical data.

*   **Display & Headline (Cinzel Decorative):** Used for "The Hook." Dramatic, oversized, and often intentionally asymmetric. 
    *   *Scale:* `display-lg` (3.5rem) / `headline-lg` (2rem).
*   **Titles & Navigation (Cinzel):** Used for UI headers and navigation. This is our "Interface Authority" font.
    *   *Scale:* `title-lg` (1.375rem).
*   **Body & Narrative (EB Garamond/Newsreader):** High-end editorial serif. Used for engineering specs and racing lore. It provides a tactile, humanistic contrast to the cold tech.
    *   *Scale:* `body-lg` (1rem).
*   **Telemetry (Space Mono/Space Grotesk):** For live data, lap times, and mechanical tolerances. 
    *   *Scale:* `label-md` (0.75rem) / `label-sm` (0.6875rem).

---

## 4. Elevation & Depth: The Layering Principle
Depth in this system is not about "drop shadows"—it is about **Atmospheric Perspective**.

*   **Tonal Layering:** To create a card, do not use a shadow. Instead, place a `surface_container_highest` object onto a `surface_dim` background.
*   **Ghost Borders:** When containment is required for complex data, use the `outline_variant` token (#4c4639) at **15% opacity**. This creates a "suggestion" of a border that feels etched rather than printed.
*   **The Glassmorphic Stack:** 
    *   **Blur:** 20px.
    *   **Border:** 1px solid, color: `primary` at 10% opacity (Top and Left edges only to simulate light catching the glass).
    *   **Fill:** `surface_container` at 60% opacity.

---

## 5. Components & Interface Elements

### Buttons (The "Sigil" Pattern)
*   **Primary:** A solid `primary_container` fill. Text in `on_primary` (Space Mono, All Caps). No border. On hover, add a 10px `primary` outer glow.
*   **Secondary (Glass):** `20px` blur, `primary` ghost border (20% opacity). 
*   **Tertiary:** Text-only in `secondary` (#bdf4ff) with a 2px underline that expands from the center on hover.

### Input Fields (Technical Wells)
Fields should feel like recessed telemetry ports. Use `surface_container_lowest` (#0e0e0e) for the fill. The active state is signaled by a 1px `secondary` (#bdf4ff) bottom border and a subtle blue "leak" glow from the bottom.

### Cards & Telemetry Modules
*   **Rule:** Forbid all divider lines.
*   **Implementation:** Group data using `Space Mono` labels. Separate sections with 24px of vertical white space or a subtle change in background tone (e.g., `surface_container_low` to `surface_container_high`).

### Custom Component: The "Lap-Marker" Chip
*   A selection chip utilizing `secondary_fixed_dim` for the text and a `0.25rem` (sm) corner radius. These should feel like small, glowing physical fuses plugged into the interface.

---

## 6. Do’s and Don’ts

### Do:
*   **Embrace the Void:** Use generous white space (or "dark space") to let the gold accents breathe.
*   **Mix Your Fonts:** Use `Cinzel Decorative` for a title, but immediately follow it with `Space Mono` telemetry to ground the mysticism in tech.
*   **Layer Glass:** Overlap glass containers slightly to show off the 20px blur effect.

### Don’t:
*   **No "Flat" Colors:** Avoid using large areas of flat #121212. Use the surface-container tiers to create micro-gradients of depth.
*   **No Standard Grids:** Avoid perfectly centered, symmetrical 3-column layouts. Try a 60/40 split where the 40% column is slightly offset vertically.
*   **No High-Contrast Borders:** Never use a 100% opaque border. It breaks the "mystic" illusion and makes the UI look like a generic template.