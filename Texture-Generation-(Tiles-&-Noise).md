# Texture Generation (Tiles & Noise)

To prevent the deep blue backgrounds (#06114F, #081663) from appearing flat, the project generates intricate overlays using pure CSS and base64 SVGs.
The Global Grain (.bg-noise-grain) is a fixed element across the entire app, set to an opacity of [0.03] and blended with overlay. It utilizes an inline data-URI SVG containing <feTurbulence type=‘fractalNoise’ baseFrequency=‘0.65’ numOctaves=‘3’ />.

This generates randomized, high-frequency static that imparts a tactile, cinematic “film stock” feel to the viewport.

## The Dot Mesh (.bg-mesh-pattern) is prominently featured in sections 2 and 3, with an opacity of [0.15]. (id say its invisible)

It employs a background-size of 40px 40px to create a grid matrix. Within this grid, a radial-gradient draws a precise 1-pixel dot at 5% white opacity (rgba(255,255,255,0.05) 1px), which instantly fades to transparency at 3px. This meticulously spaced dot-grid evokes an engineering or blueprint aesthetic.

**The CSS Mask (.nav-vertical-mask) is used for the top navigation bar. Instead of a solid background, it employs a webkit mask: mask-image: linear-gradient(to bottom, black 0%, black 50%, transparent 100%); This instructs the browser to render the navigation background at 100% opacity at the top edge, maintain it to the 50% mark, and then mathematically fade the actual element into transparency at the bottom edge, resulting in a seamless bleed into the content scrolling beneath it.**
