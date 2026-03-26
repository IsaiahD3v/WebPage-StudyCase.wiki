

**The site departs from linear CSS transitions and instead utilizes spring physics and continuous mathematical animation loops.**

# The Parallax Physics (Svelte spring) is implemented using TypeScript.

Let parallaxCoords = spring({ x: 0, y: 0 }, { stiffness: 0.03, damping: 0.1 });
let glowCoords = spring({ x: 0, y: 0 }, { stiffness: 0.1, damping: 0.3 });

**Svelte’s spring store interpolates values over time to simulate physical weight.**

## The Glow Orb (glowCoords) 

**uses a stiffness of 0.1 and damping of 0.3, closely and responsively trailing the user’s actual cursor (e.clientX, e.clientY) with a slight, fluid delay.**

The Typography Parallax (parallaxCoords) tracks normalized coordinates (-1 to 1 across the screen).

It employs an extremely low stiffness (0.03) and damping (0.1), resulting in a very loose, heavy, and slow-moving 3D shift for the “PRAXIUM” header (transform: translate({$parallaxCoords.x * 20}px…))

## The Continuous Animation Loop (requestAnimationFrame)

**The testimonial cards don’t use CSS keyframes. Instead, they employ a mathematically driven hardware-accelerated loop:**

**TypeScript**

const loop = () => {
  time += 0.01;
  frame = requestAnimationFrame(loop);
};


Every frame (approximately 60 times a second), time increments by 0.01.

The Math: transform: translateY({Math.sin(time + (i * 2)) * 30}px)

This applies a Sine wave (Math.sin) to the Y-axis. The * 30 creates an amplitude of 30 pixels (moving up 30px, then down 30px). 

The + (i * 2) offset uses the array index i to ensure the cards are out of phase with each other—meaning they bob up and down asynchronously, like buoys in the water.

Svelte Directives (in:fly, out:fade)

The form submission logic utilizes precise entry and exit timing:

out:fade={{ duration: 400 }}: The contact form takes exactly 400ms to linearly fade out of the DOM.

in:fly={{ y: 30, duration: 600, delay: 450 }}: The “Message Received” component waits 450ms (giving the form time to clear), then animates upwards from 30px below its final resting place over 600ms.