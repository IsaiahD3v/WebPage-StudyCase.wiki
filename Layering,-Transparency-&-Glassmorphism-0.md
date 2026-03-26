

# The Global Glow Orb

**A floating cursor orb serves as a dynamic lighting source:**

Opacity & Blending: It operates at an opacity of 80% (80% visibility) but employs the mix-blend-screen blend mode. This blend mode causes the orb to lighten the pixels behind it, mimicking a literal flashlight rather than a painted circle.

## Gradients: 

It utilizes a radial gradient originating at rgba(59, 130, 246, 0.4) (40% opaque blue) at the center, gradually fading to 10% opacity at 30% of its radius, and achieving absolute transparency at 60%.

## Testimonial Glassmorphism Cards

**HTML**

<div class=“bg-white/[0.04] backdrop-blur-3xl border border-white/10…”>


The “What We Do” section employs premium frosted-glass techniques.

The background is filled with 4% white color using the bg-white/[0.04] selector.

The backdrop-blur-3xl filter applies a heavy Gaussian blur to the background video and meshes behind the card.

A delicate border-white/10 (10% opacity) acts as a rim-light, defining the card’s physical edge.

Interactive fading is achieved by dynamically shifting the opacity of non-targeted cards to 0.3 (30%) when a user hovers over a specific card (onmouseenter={() => hoveredIndex = i}). This immediate focal attention draws the user’s attention to the hovered item.
