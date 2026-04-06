# Design System Specification: Editorial Fluidity

## 1. Overview & Creative North Star

This design system is built upon the Creative North Star of **"The Digital Curator."** It is an intentional departure from the rigid, modular layouts that dominate modern SaaS. Instead, it treats the login experience as a high-end editorial piece—a digital gallery where fluid art meets precision engineering. 

We are moving away from the "centered box on a white background" template. The system leverages intentional asymmetry, where the organic, swirling energy of the background art interacts directly with hyper-structured, glass-textured UI components. By using high-contrast typography scales and overlapping depth, we create an experience that feels both experimental and authoritatively professional.

---

## 2. Colors & Surface Philosophy

The palette is a sophisticated interplay of deep cosmic neutrals and vibrant, kinetic accents. 

### The Palette
- **Primary & Secondary:** Utilize `primary` (#ba9eff) and `secondary` (#ff67ad) to echo the purples and pinks of the fluid artwork.
- **Tertiary:** Use `tertiary` (#699cff) for cognitive balance, grounding the warmer tones with professional blues.
- **Background:** The foundation is `background` (#060e20), a deep ink that allows vibrant colors to pop.

### The "No-Line" Rule
Designers are strictly prohibited from using 1px solid borders to define sections or containers. Structure must be achieved through:
- **Tonal Shifts:** Placing a `surface-container-high` element against a `surface` background.
- **Organic Boundaries:** Allowing the background gradients to define the edges of the interaction space.

### The "Glass & Gradient" Rule
To achieve the signature "Curator" look, the main login card must utilize **Glassmorphism**. 
- **Surface:** Use `surface-variant` (#192540) at 40-60% opacity.
- **Backdrop Blur:** Apply a minimum of `20px` to `40px` blur to create a frosted-glass effect that bleeds the background colors through the UI.
- **Signature Textures:** Apply a subtle linear gradient from `primary` to `primary-dim` on main action buttons to give them a "liquid metal" feel.

---

## 3. Typography: The Editorial Edge

The typography system pairs the high-character **Epilogue** for display with the functional, modern **Manrope** for utility.

- **Display & Headlines (Epilogue):** These are your "Artistic Statements." Use `display-lg` (3.5rem) and `headline-lg` (2rem) with tight letter-spacing to create a bold, editorial impact. These should often be placed with intentional asymmetry to break the grid.
- **Body & Labels (Manrope):** These provide the "Professional Clarity." `body-lg` (1rem) is the workhorse for instructions, while `label-md` (0.75rem) handles the technical metadata.

The contrast between the expressive Epilogue and the clean Manrope ensures the brand feels both creative and trustworthy.

---

## 4. Elevation & Depth: Tonal Layering

We do not use shadows to simulate height; we use light and transparency.

- **The Layering Principle:** Stack containers using the surface-container tiers. A `surface-container-highest` button sits atop a `surface-container-low` glass card. This creates "soft lift" through color value rather than artificial shadows.
- **Ambient Light Shadows:** If a floating element requires a shadow (e.g., a dropdown or modal), use a large 40px–60px blur with only 6% opacity. Use the `on-surface` color tinted with `primary` for the shadow to mimic the way light reflects off the colorful background.
- **The "Ghost Border" Fallback:** If accessibility requires a stroke, use the `outline-variant` token at **15% opacity**. This creates a "glint" on the edge of the glass rather than a hard line.

---

## 5. Components

### Buttons
- **Primary:** Gradient fill (`primary` to `primary-dim`). Shape: `full` (pill-shaped). No border.
- **Secondary:** Transparent background with a `Ghost Border` and `on-surface` text.
- **States:** On hover, increase the `surface-tint` overlay by 10% to create a "glowing" effect.

### Input Fields
- **Container:** `surface-container-highest` at 30% opacity.
- **Focus State:** Transition the `Ghost Border` from 15% opacity to 100% opacity using the `tertiary` color.
- **Typography:** Labels use `label-md` in `on-surface-variant`. Input text uses `body-lg` in `on-surface`.

### Chips (Social Auth)
- Use `surface-container-low` with a `lg` (1rem) roundedness. 
- Avoid icons with boxes; use "naked" icons centered in the glass container to maintain the minimalist, high-end feel.

### Cards (Login Container)
- **Rules:** No dividers. Separate the "Sign In" header from the form using `2rem` of vertical whitespace. 
- **Glassmorphism:** Apply a 1px `Ghost Border` only to the top and left edges to simulate a directional light source hitting the glass.

---

## 6. Do's and Don'ts

### Do
- **Do** overlap elements. Let the corner of the login card slightly obscure a portion of the fluid background art to create depth.
- **Do** use large amounts of negative space. The "Editorial" look relies on the layout feeling "expensive" and uncrowded.
- **Do** use the `primary-fixed` and `secondary-fixed` tokens for subtle accent text that needs to remain legible against dark glass.

### Don't
- **Don't** use pure black (#000000) for shadows or backgrounds. Always use the deep navy `surface` or `surface-container-lowest`.
- **Don't** use 90-degree angles for primary containers. Stick to the `xl` (1.5rem) or `lg` (1rem) roundedness to match the fluid nature of the brand.
- **Don't** use standard "Error Red." Use the refined `error` (#ff6e84) and `error-container` (#a70138) tokens to ensure the error states feel integrated into the vibrant palette.

---

*This document serves as the foundation for all future iterations. When in doubt, prioritize the "soul" of the composition over the rigidity of the grid.*