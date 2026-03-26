# Application Layout: Full-Viewport Snapping

**The application’s fundamental layout rejects traditional body scrolling in favor of a strictly controlled, full-viewport snapping mechanism. **


## The Container

The core container establishes the snapping rules and hides native scroll elements to create a presentation-like experience.

**html**
<div class="snap-y snap-mandatory h-screen overflow-y-scroll scroll-smooth relative z-10...">
  </div>



## snap-y snap-mandatory: 

**Forces the browser’s scroll engine to strictly lock onto the nearest defined snap point along the Y-axis. The user cannot rest halfway between sections.**
  
## Scrollbar Hiding: 

**Custom CSS** (.snap-y::-webkit-scrollbar { display: none; }and -ms-overflow-style: none) completely conceals the visual scrollbar, creating the illusion of a presentation-style deck instead of a webpage.

## Programmatic Navigation
**TypeScript**

function scrollTo(element: HTMLElement | undefined) {
  if (element) element.scrollIntoView({ behavior: ‘smooth’ });
}

The $state() runes sectionHero, sectionWhatWeDo, and sectionGetInTouch are directly linked to the <section> nodes. 


**When a user clicks a nav link or the bouncing down-arrow, the scrollTo function bypasses the user’s mouse wheel and utilizes the native Web API scrollIntoView with a smooth easing behavior to precisely reach the top edge of the target section.**