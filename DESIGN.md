# Design System Document: Culinary Fluidity

## 1. Overview & Creative North Star
**The Creative North Star: "The Gastronomic Curator"**
This design system moves away from the rigid, utility-first grid of standard food apps. Instead, it adopts an editorial, "high-end magazine" approach. We are not just listing food; we are curating an experience. The system thrives on **intentional asymmetry**, where large imagery breaks the container bounds, and **tonal layering** replaces harsh structural lines. 

The goal is to evoke the feeling of a modern, sun-drenched kitchen. By utilizing oversized typography, generous white space (breathing room), and soft, organic shapes, we create an energetic yet premium interface that feels both appetizing and effortless.

---

## 2. Colors & Surface Architecture
The palette is rooted in warmth and freshness, utilizing a sophisticated range of "edible" tones.

### Color Tokens
*   **Primary (The Heat):** `primary (#994100)` and `primary_container (#ff7a23)`. Use these for the "hero" moments—the main "Ne Yesem?" call to action.
*   **Secondary (The Freshness):** `secondary (#006a2d)`. Reserved for "Healthy" tags, "Success" states, and "Favorites."
*   **Neutral (The Canvas):** `surface (#f4f6ff)` and `tertiary_container (#fcf1c5)`. This is our "Soft Cream" base that keeps the app feeling warm rather than clinical.

### The "No-Line" Rule
**Borders are prohibited for sectioning.** To separate a recipe card from the background or a category slider from a header, use background shifts. 
*   Place a `surface_container_lowest` (#ffffff) card on a `surface` (#f4f6ff) background.
*   Use `surface_container_low` (#eaf1ff) to define a secondary content area.
*   **The Ghost Border:** If a boundary is legally required for accessibility, use `outline_variant` at **15% opacity**. Never 100%.

### Signature Textures: Glass & Gradient
To add "soul," avoid flat orange blocks. 
*   **Gradients:** Apply a linear gradient from `primary` to `primary_container` on large action buttons to simulate depth and heat.
*   **Glassmorphism:** For floating navigation bars or "Quick View" overlays, use `surface` at 70% opacity with a `24px` backdrop blur. This allows the vibrant food photography to bleed through the UI, making the experience immersive.

---

## 3. Typography
We use a dual-font pairing to balance personality with extreme readability.

*   **Display & Headlines (Plus Jakarta Sans):** Used for appetite-whetting titles. It’s charismatic and modern.
    *   *Usage:* `display-lg` (56px) for "Günün Menüsü" (Menu of the Day).
*   **Body & Labels (Inter):** Used for ingredients, instructions, and UI metadata.
    *   *Usage:* `body-md` (14px) for ingredient lists; `label-md` (12px) for "15 dk" prep time tags.
*   **Editorial Scale:** We use high-contrast sizing. A `headline-lg` title should sit immediately next to a `body-sm` metadata tag to create a rhythmic, professional hierarchy.

---

## 4. Elevation & Depth: Tonal Layering
We reject the "drop shadow on everything" trend. Depth is achieved through the **Layering Principle**.

*   **Stacking Tiers:** 
    *   Level 0 (Base): `surface`
    *   Level 1 (Cards): `surface_container_lowest`
    *   Level 2 (Active Elements): `surface_container_high`
*   **Ambient Shadows:** For the main "Karar Ver!" (Decide!) button, use an extra-diffused shadow: `offset-y: 12px, blur: 24px, color: on_surface @ 6%`.
*   **Nesting:** A recipe tag (`tertiary_fixed_dim`) should be nested inside a white card. The color shift provides the "lift" without a single pixel of shadow.

---

## 5. Components

### Buttons (Butonlar)
*   **Primary:** High-radius (`xl: 3rem`), gradient fill (`primary` to `primary_container`), `on_primary` text.
*   **Secondary:** Ghost style. No fill, `outline_variant` at 20% opacity, `primary` text.
*   **Floating Action (FAB):** For the "Randomize" feature, use a circular `full` radius with a Glassmorphic background.

### Cards (Kartlar)
*   **The Recipe Card:** Must use `lg` (2rem) corner radius. 
*   **Visual Rule:** Images should occupy the top 60% of the card. 
*   **Forbid Dividers:** Use `1.5rem` of vertical whitespace to separate the "Title" from the "Description," never a horizontal line.

### Chips (Etiketler)
*   **Filter Chips:** Use `surface_container_high` for unselected and `primary_container` for selected.
*   **Interaction:** On tap, the chip should scale slightly (1.05x) rather than just changing color.

### Input Fields (Giriş Alanları)
*   **Style:** Minimalist. No bottom line. Use `surface_container_low` as a full-bleed background fill with an `md` (1.5rem) radius.
*   **Active State:** The background shifts to `surface_container_lowest` with a subtle `primary` glow.

### Custom App Components: "The Mood Slider"
A playful horizontal slider using a `primary` track and a `secondary` thumb, used to filter food by "Açlık Seviyesi" (Hunger Level).

---

## 6. Do’s and Don’ts

### Do
*   **Do** use Turkish copy that is energetic: "Afiyet Olsun!" instead of "Tamam."
*   **Do** allow food photography to break out of its container (Negative Margin) to create 3D depth.
*   **Do** use `lg` (2rem) and `xl` (3rem) corner radiuses to maintain the "Soft & Friendly" vibe.

### Don't
*   **Don't** use pure black (#000000). Use `on_surface` (#252f3d) for all text to keep the "Editorial" softness.
*   **Don't** use 1px dividers. If you feel the need for a line, add `24px` of empty space instead.
*   **Don't** use small, sharp corners. If it's not rounded, it doesn't belong in this system.