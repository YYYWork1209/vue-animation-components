### 1. CountUp – Spring Physics Number Counter

**CountUp Spec (Vue 3 + TS)**

- Renders a `<span>`, displays the number via `textContent`.
- Props: `to`(number, required), `from`(number, 0), `direction`('up'|'down', 'up'), `duration`(number, 2), `delay`(number, 0), `className`(string, ''), `startWhen`(bool, true), `separator`(string, ''), `locale`(string, 'en-US'), `onStart`(func), `onEnd`(func).
- Animation: Spring physics simulation. Stiffness = 100/duration, damping = 20+40/duration. Acceleration = (target - current) * stiffness - velocity * damping. Timestep 0.016s via requestAnimationFrame. Stops when both displacement and velocity < 0.01, snapping to target.
- Start condition: `startWhen=true` AND element enters viewport (IntersectionObserver, threshold=0). After entering view, waits `delay` seconds before starting.
- Formatting: Round to integer, `Intl.NumberFormat(locale, { useGrouping: !!separator })`, then replace commas with `separator`.
- Reactivity: Watch `from`/`to`/`direction` → reset current value and start flag; watch `startWhen` → attempt start when it becomes `true`.
- Lifecycle: `onMounted` sets up Observer; `onUnmounted` cleans up animation and Observer.
- **Accessibility**: MUST respond to `prefers-reduced-motion` — when matched, `cancelAnimationFrame` and display target value directly.

---

### 2. AnimatedContent – Scroll-Triggered GSAP Translate/Scale

**AnimatedContent Spec (Vue 3 + GSAP)**

- Renders a `<div ref="containerRef">` containing `<slot />`, supports `className` prop.
- Props: `distance`(100), `direction`('vertical'|'horizontal', 'vertical'), `reverse`(bool, false — controls offset direction: positive/negative), `duration`(0.8, seconds), `ease`('power3.out'), `initialOpacity`(0), `animateOpacity`(bool, true), `scale`(1), `threshold`(0.1 — scroll trigger start = `top ${(1-threshold)*100}%`), `delay`(0), `className`(''). Event: `complete`.
- Animation: Use `gsap.set` for initial state (translate, opacity, scale), then `gsap.to` to animate to end state (translate 0, scale 1, opacity 1). Direction & distance: if `direction='horizontal'` use x, else y; when `reverse=false`, initial offset = +distance, when `reverse=true`, initial offset = -distance. Opacity only applies `initialOpacity` when `animateOpacity=true`, otherwise initial opacity = 1.
- Scroll trigger: `ScrollTrigger` bound to `containerRef`, `start: 'top ${(1-threshold)*100}%'`, `toggleActions: 'play none none none'`, `once: true`.
- Reactivity: Watch all prop changes — kill all existing ScrollTriggers and GSAP animations on the element, then re-set initial state and create new ScrollTrigger animation.
- Lifecycle: `onMounted` sets up initial animation and trigger; `onUnmounted` kills all ScrollTriggers and GSAP animations on the element.
- Styling: Component itself has no styles — all transforms handled by GSAP inline styles.
- **Accessibility**: MUST respond to `prefers-reduced-motion` — skip animation and show end state directly.

---

### 3. FadeContent – Scroll Fade-In (CSS Transition)

**FadeContent Spec (Vue 3 + CSS transition)**

- Renders a `<div>` containing `<slot />`, supports `className` prop.
- Props: `blur`(bool, false), `duration`(number, 1000, unit: ms), `easing`(string, 'ease-out'), `delay`(number, 0), `threshold`(number, 0.1), `initialOpacity`(number, 0), `className`(string, '').
- Behavior: Uses `IntersectionObserver` to watch the element with the given `threshold`. When the element enters the viewport, stop observing immediately, then after `setTimeout` delay of `delay` ms, set internal `inView` state to `true`.
- Style (inline binding):
  - `opacity`: `inView ? 1 : initialOpacity`
  - `transition`: `opacity ${duration}ms ${easing}, filter ${duration}ms ${easing}`
  - `filter`:
    - If `blur=true`: `inView ? 'blur(0px)' : 'blur(10px)'`
    - If `blur=false`: `'none'`
- Lifecycle: `onMounted` creates and starts observing the element; `onUnmounted` disconnects the observer.
- **Accessibility**: MUST respond to `prefers-reduced-motion` — set `inView = true` directly, skipping the transition.
- No external dependencies (pure CSS transition).

---

### 4. Magnet – Mouse Magnetic Follow

**Magnet Spec (Vue 3)**

- Renders a two-layer structure: outer wrapper (`position: relative; display: inline-block`), inner element (receives `transform: translate3d(x, y, 0)` with transition).
- Props:
  - `padding` (number, 100) — extra distance (px) beyond the element's width/height within which the mouse is tracked
  - `disabled` (bool, false) — disables the magnetic effect
  - `magnetStrength` (number, 2) — divisor for the offset (larger values produce smaller offsets)
  - `activeTransition` (string, 'transform 0.3s ease-out') — transition style when active
  - `inactiveTransition` (string, 'transform 0.5s ease-in-out') — transition style when inactive
  - `wrapperClassName` / `innerClassName` (string, '') — custom classes for outer/inner elements
- Behavior:
  - Listens to global `mousemove` events
  - Gets the outer element's bounding rect (`getBoundingClientRect`) and its center
  - Calculates mouse-to-center offset: `offsetX = (mouseX - centerX) / magnetStrength`, same for `Y`
  - Activation condition: `|mouseX - centerX| < width/2 + padding` AND `|mouseY - centerY| < height/2 + padding`
  - When condition met: `isActive = true`, inner offset set to `(offsetX, offsetY)`
  - When condition not met: `isActive = false`, offset reset to `(0,0)`
- Transition style: switches `transition` property based on `isActive` (`activeTransition` / `inactiveTransition`)
- Reacts to `disabled` changes: when disabled, immediately resets offset to zero and sets `isActive = false`
- Lifecycle: `onMounted` adds global mousemove listener, `onUnmounted` removes it
- Styling: outer `relative + inline-block`, inner `will-change: transform`; actual appearance is user-defined via slot
- **Accessibility**: MUST respond to `prefers-reduced-motion` — when matched, disable magnetic effect (equivalent to `disabled=true`).

---

### 5. AnimatedList – Scroll List Animation + Keyboard Navigation

Below is the concise spec for the **AnimatedList component** (Vue 3 + motion-v):

**AnimatedList Spec**

- Renders an outer container (`relative w-[500px]`, can overlay custom `className`) with an inner scrollable list container (`max-h-[400px] overflow-y-auto`) and a slot (each item wrapped in `Motion`).
- Props:
  - `items` (string[], default 15 sample items)
  - `showGradients` (bool, true) — show top/bottom gradient masks
  - `enableArrowNavigation` (bool, true) — enable keyboard ArrowUp/ArrowDown/Tab + Enter navigation
  - `className` / `itemClassName` (string, '')
  - `displayScrollbar` (bool, true) — whether to display scrollbar styling
  - `initialSelectedIndex` (number, -1)
- Animation (using `motion-v`):
  - Initial state per item: `scale: 0.7, opacity: 0`
  - Animate state: when `getItemInView(index)` returns `true`, transition to `scale: 1, opacity: 1`; otherwise maintain initial state
  - Transition: `duration: 0.2, delay: 0.1`
  - `getItemInView` determines whether each item is visible in the scroll container via `getBoundingClientRect` (updated in real time)
- Scroll gradients:
  - Top gradient (height 50px, from `#0b0b0b` to transparent), `opacity = min(scrollTop/50, 1)`
  - Bottom gradient (height 100px, from `#0b0b0b` to transparent), `opacity = min(bottomDistance/50, 1)` (0 when scroll height <= visible height)
  - Gradient elements have `pointer-events: none`
- Keyboard navigation:
  - Listens to `keydown` (ArrowDown / Tab (no Shift) -> next item; ArrowUp / Tab+Shift -> previous item; Enter -> trigger selection and emit `itemSelected`)
  - Selected item auto-scrolls into view (50px extra top/bottom padding, `smooth` scroll)
  - Navigation temporarily sets a `keyboardNav` flag, cleared after scroll completes
- Interaction:
  - Mouse hover: sets `selectedIndex`
  - Click: sets `selectedIndex` and `emit('itemSelected', item, index)`
  - Selected item background changes to `#222` (default `#111`)
- Scroll listener: updates top/bottom gradient opacity and calls `updateItemsInView` to refresh each item's visibility (triggering motion animation re-evaluation)
- Lifecycle: `onMounted` adds keyboard listener if `enableArrowNavigation`, initializes all items as visible, updates true visibility after 100ms delay; `onUnmounted` removes listener
- Style dependency: uses Tailwind classes (`w-[500px]`, `max-h-[400px]`, `bg-[#111]`, etc.), but core logic does not depend on Tailwind — plain CSS can substitute.
- **Accessibility**: MUST respond to `prefers-reduced-motion` — when matched, all items display in their final state (`scale:1, opacity:1`).

---

### 6. CardSwap – 3-Card Cyclic Swap

Below is the concise spec for the **CardSwap component** (Vue 3 + GSAP 3D card swap):

---

**CardSwap Spec**

- **Feature**: Cyclic swap animation for 3 cards (stacking effect: the frontmost card drops down, the remaining cards move forward, and the dropped card returns to the back of the queue).
- **Structure**:
  - Outer container: `perspective-[900px] overflow-visible`, absolutely positioned `bottom-0 right-0`, supports custom `width`/`height`.
  - 3 inner cards: absolutely positioned, `top-1/2 left-1/2`, `transform-style:preserve-3d`, same width/height as container.
  - Each card's content is defined via named slots `#card-0`, `#card-1`, `#card-2`, with click event binding `@card-click(index)`.

- **Props**:
  - `width` / `height` (number|string, 500/400) — card dimensions
  - `cardDistance` (number, 60) — horizontal spacing (px)
  - `verticalDistance` (number, 70) — vertical spacing (px)
  - `delay` (number, 5000) — interval between swaps (ms)
  - `pauseOnHover` (bool, false) — pause animation on hover
  - `skewAmount` (number, 6) — card skew angle (deg)
  - `easing` ('linear' | 'elastic', 'elastic') — animation easing type

- **Position calculation (makeSlot)**:
  - Initial position for card i (0-indexed):
    - `x = i * cardDistance`
    - `y = -i * verticalDistance`
    - `z = -i * cardDistance * 1.5`
    - `zIndex = totalCards - i` (frontmost has highest zIndex)

- **Swap animation (swap)**:
  - Current `order` initialized to `[0,1,2]`.
  - Take the frontmost card `front` and its DOM element.
  - Animation timeline:
    1. `front` card moves down `y += 500` (drop), duration `durDrop`, easing `ease`.
    2. Remaining cards recalculate `slot` in new order (`i=0` maps to original 2nd card, `i=1` maps to original 3rd card) and move `x,y,z` to new positions, duration `durMove`, stagger 0.15s.
    3. Set the dropped card `front`'s `zIndex` to last (lowest `zIndex`), set `x` and `z` to the new last card's `slot` values, then move `y` back to the correct position (`y = backSlot.y`), duration `durReturn`.
  - On completion, update `order = [rest..., front]`.
  - Uses `setInterval` to trigger `swap` every `delay` ms.

- **Easing parameters (per `easing`)**:
  - `elastic` mode:
    - `ease: 'elastic.out(0.6,0.9)'`, `durDrop: 2`, `durMove: 2`, `durReturn: 2`, `promoteOverlap: 0.9`, `returnDelay: 0.05`
  - `linear` mode:
    - `ease: 'power1.inOut'`, `durDrop: 0.8`, `durMove: 0.8`, `durReturn: 0.8`, `promoteOverlap: 0.45`, `returnDelay: 0.2`

- **Reactivity**:
  - Watch `cardDistance`, `verticalDistance`, `skewAmount` changes -> call `updateCardPositions()` to reposition (without restarting animation).
  - Watch `delay` changes -> clear old setInterval, restart with new interval.
  - Watch `pauseOnHover` changes -> reattach hover listeners.

- **Lifecycle**:
  - `onMounted`: initializes card positions (`initializeCards`), starts animation `startAnimation()` (runs one swap first, then sets setInterval), sets up hover listeners.
  - `onUnmounted`: stops animation (clears interval and timeline), removes hover listeners.

- **Dependency**: `gsap`
- **Accessibility**: MUST respond to `prefers-reduced-motion` — when matched, skip animation and show final state directly.

- **Styling**: Container and cards use fixed Tailwind classes (flexibly replaceable with plain CSS); the core relies on 3D transforms and perspective.

---

### 7. Counter – Multi-Digit Number Reel

Below is the concise spec for the **Counter component** (Vue 3 + motion-v digit reel):

---

**Counter Spec**

- **Feature**: Vertical scrolling digit reel, each place scrolls independently, supports arbitrary place values (e.g., hundreds, tens, ones).
- **Structure**:
  - Outer container `relative inline-block`, inner `flex overflow-hidden`.
  - Each digit is a fixed-width `1ch` `div`, internally rendering digits 0-9 in a loop using `Motion` (`tag="span"`, absolutely positioned `top-0 left-0`), scrolling via `animate.y`.
  - Optional top/bottom gradient masks to fade edges.

- **Props**:
  - `value` (number) — currently displayed numeric value
  - `fontSize` (number, 100) — digit font size (px)
  - `padding` (number, 0) — vertical padding per digit (actual height = fontSize + padding)
  - `places` (number[], [100,10,1]) — place value for each digit position (e.g., 100 = hundreds place, digit shown = floor(value/100) % 10)
  - `gap` (number, 8) — spacing between digit places (px)
  - `borderRadius` (number, 4) — container border radius
  - `horizontalPadding` (number, 8) — container horizontal padding
  - `textColor` (string, 'white')
  - `fontWeight` (string|number, 'bold')
  - `containerStyle` / `counterStyle` / `digitStyle` (CSSProperties) — custom styles
  - `gradientHeight` (number, 16) — gradient mask height
  - `gradientFrom` / `gradientTo` (string, 'black' / 'transparent')
  - `topGradientStyle` / `bottomGradientStyle` (CSSProperties) — fully customized gradient styles

- **State management**:
  - `springValues` (Record<number, number>) — stores the currently displayed digit for each place (i.e., floor(value / place) % 10)
  - `digitHeight` = fontSize + padding (px)
  - `positionCache` (Map) — caches (place, digit, springValue) -> final Y offset to avoid redundant computation

- **Core method `getDigitPosition(place, digit)`**:
  1. Get the current digit for this place: `placeValue = springValues[place] % 10`
  2. Compute relative offset steps: `offset = (10 + digit - placeValue) % 10`
  3. Initial position: `position = offset * digitHeight`
  4. If `offset > 5`, then `position -= 10 * digitHeight` (takes shorter path, wrapping in the opposite direction)
  5. Return `position` (negative = scroll upward)

- **Reactivity**:
  - Watch `value` changes: for each place, compute new `floor(value/place)`, update `springValues[place]` if different -> triggers `Motion` to recompute Y position.
  - Watch `digitHeight` changes: clear `positionCache`.

- **Initialization**: `initializeSpringValues` sets `springValues` for each place based on the initial `value`.

- **Dependency**: `motion-v`
- **Accessibility**: MUST respond to `prefers-reduced-motion` — when matched, skip animation and show final state directly.

- **Gradient masks**: Two absolutely positioned divs (top and bottom), defaulting to semi-transparent `linear-gradient`, with `pointer-events: none` to avoid blocking clicks.

---

### 8. Dock – macOS-Style Dock Bar

Below is the concise spec for the **Dock component** (Vue 3 + motion-v elastic dock bar):

---

**Dock** (macOS-style dock bar, elastic icon scaling + label tooltip)

- **Structure**: Bottom-fixed panel (absolutely positioned bottom-2), icons arranged horizontally. As the mouse moves over the panel, each icon's size scales dynamically based on its distance from the cursor; a text label is shown on hover.
- **Animation**: Uses `motion-v`'s `<Motion>` component `:animate` / `:transition` props for smooth physics spring effects. Mouse coordinates are tracked as Vue refs via native `mousemove` events. Each icon's target scale is computed from mouse distance and passed to `<Motion :animate="{ width, height }" :transition="springConfig" />` for spring transitions.
- **Scaling logic (per icon)**:
  - Tracks global mouse X coordinate `mouseX` (Infinity = mouse left)
  - Computes mouse-to-icon-center distance: `mouseDistance = mouseX - (icon left edge + icon width/2)`
  - Target size: `targetSize = mapRange(mouseDistance, [-distance, 0, distance], [baseItemSize, magnification, baseItemSize])` (max at distance=0)
  - The mapped target size is fed as `<Motion>`'s `:animate` value, paired with `:transition="{ type: 'spring', ...spring }"` for elastic scaling.
- **Panel height dynamics**: `isHovered` drives panel height from `panelHeight` to `maxHeight = max(dockHeight, magnification*1.5+4)`, via `<Motion :animate="{ height: isHovered ? maxHeight : panelHeight }" :transition="springConfig" />` with spring transition.
- **Label**: Only shown when `isHovered` is true, absolutely positioned above the icon, white text on dark background with rounded corners.
- **Props**:
  - `items`: array, each containing `icon` (render function), `label` (string or function), `onClick`
  - `baseItemSize`(50), `magnification`(70), `distance`(200) — scaling range and distance threshold
  - `panelHeight`(64), `dockHeight`(256) — panel normal/max height
  - `spring`: `{ mass:0.1, stiffness:150, damping:12 }`
- **Interaction**: Mouse entering the panel starts tracking; mouse leaving sets `mouseX` ref to `Infinity` (or `null`), icons return to original size, panel height restores.
- **Accessibility**: MUST respond to `prefers-reduced-motion` — when matched, disable spring animation; icons remain at `baseItemSize`.

---

### 9. Folder – Folder with Expanding Papers

Below is the concise spec for the **Folder component** (Vue 3 pure CSS 3D folder flip):

---

**Folder** (macOS-style folder, hover/click to expand papers)

- **Structure**: Outer scale container `transform: scale(size)`, inner folder body (relative positioning, 100px wide x 80px tall, background = folder primary color) contains:
  - Small top tab (30px wide x 10px tall, positioned at bottom 98%, left 0)
  - Up to 3 "papers" (absolutely positioned, bottom 10%, centered via left 50% translate, ascending zIndex)
  - Front and back "flap" layers (absolutely positioned, covering the entire body, simulating 3D flip)

- **Interaction**: Click toggles `open` state. When closed, hovering moves the folder up `-translateY-2`, papers move up `group-hover:translate-y-0`, front/back flaps apply `skew(±15deg) scaleY(0.6)` 3D flip effect.

- **Paper animation** (key):
  - When closed: paper1 70%w 80%h, paper2 80%w 70%h, paper3 90%w 60%h; all horizontally centered, Y offset 10%.
  - When expanded (open=true): three papers fly to different positions with rotation: paper1 `translate(-120%, -70%) rotate(-15deg)`, paper2 `translate(10%, -70%) rotate(15deg)`, paper3 `translate(-50%, -100%) rotate(5deg)`. Width/height become uniformly 80% or 90%.
  - Transition `transition: all 0.3s ease-in-out`.

- **Color handling**:
  - Primary color `color` (default #27FF64) used for front and back flaps.
  - Folder backplate/tab = `darkenColor(color, 0.08)` (darkened 8%)
  - Papers 1/2/3 = white darkened by 10%/5%/0% respectively (i.e., #e6e6e6, #f2f2f2, #ffffff).

- **props**:
  - `color` (string, '#27FF64')
  - `size` (number, 1) — overall scale
  - `items` (string[], []) — up to 3 items displayed; fewer are padded with null
  - `className` (string, '') — outer class

- **Flap styles**:
  - `frontClass`/`rightClass`: absolutely positioned, 100% width/height, border-radius `5px 10px 10px 10px`. When closed, hover triggers `skew(15deg) scaleY(0.6)`; when open, applied directly.
  - Uses `group-hover` for hover effects.

- **Accessibility**: MUST respond to `prefers-reduced-motion` — when matched, disable transition animations and show open/closed final state directly.
- **Dependency**: No third-party libraries (pure CSS transitions + simple color utility function).

---

### 10. GlassIcons – Glass Morph Icon Grid

Below is the concise spec for the **GlassIcons** component (Vue 3 glass morph icon grid, hover 3D flip + frosted glass effect):

---

**GlassIcons** (glass morph icon grid, hover 3D flip + frosted glass + label float)

- **Structure**: Responsive grid (default `grid-cols-2 md:grid-cols-3`, gap `5em`), each icon is a `<button>` element with three child layers:
  1. **Bottom layer (colored gradient rounded block)**: Absolutely positioned, 100% width/height, border-radius `1.25em`, initial rotation `15deg`, on hover `rotate(25deg) translate3d(-0.5em, -0.5em, 0.5em)`, transition `duration-300 ease-cubic-bezier(0.83,0,0.17,1)`.
  2. **Middle layer (frosted glass rounded block)**: Absolutely positioned, 100% width/height, background `hsla(0,0%,100%,0.15)`, `backdrop-filter: blur(0.75em)`, inner shadow `0 0 0 0.1em hsla(0,0%,100%,0.3) inset`, on hover `translateZ(2em)`. Centers the icon inside via `<i :class="item.icon">`.
  3. **Top layer (label text)**: Absolutely positioned `top-full left-0 right-0`, centered, white, initial `opacity:0`, on hover `opacity:1` and `transform: translateY(20%)`.

- **Animation triggers**: `group` + `group-hover` for hover effects, no JS required.

- **Color mapping**: `gradientMapping` pre-defines six named-color linear gradients (blue/purple/red/indigo/orange/green); `getBackgroundStyle` returns the `background` style. If no mapping exists, the raw color value is used directly.

- **Props**:
  - `items`: array, each containing `icon` (PrimeIcons class name), `color` (mapping key or arbitrary color value), `label` (string), `customClass` (optional)
  - `className`: extra class for the grid container

- **Responsive**: Outer container uses `py-[3em] overflow-visible`, buttons set `perspective:24em`, `transform-style:preserve-3d`, fixed size `4.5em`.
- **Accessibility**: MUST respond to `prefers-reduced-motion` — when matched, disable all 3D transforms and transition animations.

- **Dependency**: None (only CSS transforms and transitions; icon library provided by user).

---

### 11. GlassSurface – Advanced Glass Morph Container (SVG Filter)

Spec for **GlassSurface** (Vue 3 advanced frosted glass surface, with SVG displacement/chromatic aberration filters and fallback):

---

**GlassSurface** (Advanced glass morph container with SVG displacement map + chromatic aberration + auto dark mode)

- **Purpose**: Creates a container with complex glass texture (frosted glass, chromatic aberration, edge glow) that can hold any content. Supports auto dark mode adaptation and provides fallback styling.

- **Core Mechanism**:
  1. Uses **SVG `<filter>` displacement mapping (`feDisplacementMap`)**: offsets red, green, and blue channels independently, then blends them (`feBlend` mode="screen"), and finally blurs (`feGaussianBlur`).
  2. Displacement map source: dynamically generated inline SVG (`feImage`) containing two linear gradients (red/blue) and a semi-transparent rectangle to control displacement direction.
  3. Applied via `backdrop-filter: url(#filterId)`.

- **Fallback Strategy**:
  - Detects `CSS.supports('backdrop-filter', ...)` and browser features (excludes Safari/Firefox which have poor `url()` support).
  - When supported: uses SVG filter + background opacity + inner/outer shadow.
  - When unsupported: falls back to plain `backdrop-filter: blur(12px) saturate(...)` or transparent background + border.

- **Props** (main):
  - `width` / `height` (string|number) – container dimensions
  - `borderRadius` (number, 20) – border radius px
  - `borderWidth` (number, 0.07) – border ratio (for edge padding)
  - `brightness` (number, 70) – internal semi-transparent rectangle brightness (%)
  - `opacity` (number, 0.93) – internal rectangle opacity
  - `blur` (number, 11) – internal rectangle blur (px)
  - `displace` (number, 0.5) – final Gaussian blur sigma
  - `backgroundOpacity` (number, 0) – background opacity
  - `saturation` (number, 1) – saturation (applied to backdrop-filter)
  - `distortionScale` (number, -180) – base displacement strength
  - `redOffset`/`greenOffset`/`blueOffset` (number, 0/10/20) – per-channel additional offset (actual scale = distortionScale + offset)
  - `xChannel` / `yChannel` ('R','G','B', default R/G) – x/y channel selection for displacement map
  - `mixBlendMode` (string, 'difference') – blend mode for red/blue gradients in displacement map
  - `className` / `style` – custom styles

- **Dynamic SVG Map Generation**:
  - Watches container actual size (ResizeObserver) and all related prop changes, dynamically generates SVG containing red/blue linear gradients and converts to data URI to update `<feImage>`.
  - Gradient edges are inset by `borderWidth` to create glass highlight edges.

- **Dark mode**: auto-detects `prefers-color-scheme`, adjusts background, shadow, and border colors.

- **Focus style**: provides different outline colors based on dark mode.

- **Accessibility**: MUST respond to `prefers-reduced-motion`; when matched, disable SVG filter animations and fall back to static blur styling.
- **Dependencies**: No third-party libs, Vue 3 + native DOM APIs only.

---

### 12. InfiniteMenu – WebGL 3D Spherical Menu

Spec for **InfiniteMenu**:

---

**InfiniteMenu** (WebGL2 3D spherical menu, drag rotation + auto snap)

- **Purpose**: Distributes menu items (with image, title, description, link) on discs positioned at icosahedron vertices, forming a draggable spherical grid. On release, auto-snaps to the nearest item, shows details, and opens the link via a bottom button click.

- **Core tech**: WebGL2 + `gl-matrix`. Vertex shader produces stretch deformation based on rotation velocity.

- **Geometry Construction**:
  - Position basis: `IcosahedronGeometry` (icosahedron), subdivided once then spherified (radius 2), yielding a vertex array (one disc per vertex).
  - Disc model: `DiscGeometry` (56 segments, radius 1), each menu item is a disc instance.

- **Texture Atlas**:
  - Computes `atlasSize = ceil(sqrt(items.length))`, each cell 512x512.
  - Async loads all `item.image`, draws onto canvas, generates WebGL texture. Disc UVs map to corresponding cell.

- **Interaction Control (ArcballControl)**:
  - Listens to canvas pointer events, implements rotation via quaternions.
  - While dragging: records velocity and axis (`rotationVelocity`, `rotationAxis`).
  - When not dragging: finds the vertex most facing the camera (max dot product of normal and view direction), slowly snaps (`snapTargetDirection`), updates `activeItem` (vertex index % items.length).
  - Calls `update(deltaTime)` each frame, updating `orientation`.

- **Animation Details**:
  - Vertex shader: receives `uRotationAxisVelocity`, computes stretch direction and intensity, offsets vertex positions (enhances motion feel).
  - Fragment shader: samples from atlas, controls opacity based on normal Z component (`vAlpha`).

- **Instanced Rendering**:
  - Each vertex position maps to one disc instance; model matrix computed dynamically (translate to sphere surface, orient toward camera, scale).
  - Uses `gl.drawElementsInstanced` to render all discs in a single draw call.

- **Props**:
  - `items`: `{ image: string, title?: string, description?: string, link?: string }[]`
  - `scale` (number, 1.0): camera distance (`camera.position.z = scale`)

- **Exposed state (defineExpose)**:
  - `activeItem`: current selected item index (`number`), auto-updated by rotation snap logic.
  - `isMoving`: whether currently dragging or in inertia motion (`boolean`), used to control UI layer opacity and translate animations.

- **Events (emit)**:
  - `itemSelect(index: number)`: fired when the snapped item changes.

- **Vue interaction layer**:
  - Title/description/button are absolutely positioned above the canvas, toggling CSS classes based on `isMoving` to control visibility and translation.
  - Button click: opens current `activeItem.link` (new window or route).

- **Lifecycle**:
  - `onMounted`: initializes `InfiniteGridMenu`, starts `requestAnimationFrame` loop.
  - `onBeforeUnmount`: destroys instance, removes resize listener.
  - Watches `items` / `scale` changes: recreates instance.

- **Styling**:
  - canvas full-size, `cursor: grab/grabbing`.
  - Absolutely positioned title (top-left), description (bottom-right), button (bottom-center), toggling classes based on `isMoving` for show/hide and translation.

- **Loading & error handling**: shows placeholder state during async texture atlas loading; on individual image load failure, fills the corresponding disc with a solid color without affecting overall interaction.
- **Dependencies**: `gl-matrix` (no other WebGL helper libs).
- **Accessibility**: MUST respond to `prefers-reduced-motion`; when matched, disable animation loop and show static view directly.

---
### 13. PillNav – Pill Navigation Bar

**PillNav** (Responsive pill navigation bar, hover circle expansion + label shift)

- **Purpose**: Desktop nav items render as “pills”; on hover, the bottom circle expands and pushes the label upward, revealing highlight text. Supports logo rotation animation and mobile hamburger menu collapse.
- **Core animation** (per item, independent):
  - Circle size calculation: from pill width/height `w,h`, circumscribed circle radius `R=(w^2/4+h^2)/(2h)`, diameter `D=2R+2`, offset `delta=R-sqrt(R^2-w^2/4)+1`. Circle is absolutely positioned at bottom `-delta`, width/height `D`, `transform-origin` at `50% (D-delta)`.
  - On hover GSAP timeline: circle `scale` to 1.2 (`duration:2`), `.pill-label` moves up by `-(h+8)`, `.pill-label-hover` moves up from below and fades in (initial `y=h+12,opacity:0` -> `y:0,opacity:1`). On leave, reverses (`tweenTo(0)`).
  - Uses `tl.tweenTo` for smooth transitions (`duration:0.3`/`0.2`).
- **Logo animation**: on logo hover, `rotate:0->360` (`duration:0.2`).
- **Mobile**:
  - Hamburger menu click toggles `isMobileMenuOpen`, GSAP animation controls menu: on show `visibility:visible`, `from({opacity:0,y:10})` to `{opacity:1,y:0}`; on hide inverse, then `visibility:hidden`.
  - Menu items change background/text color on hover (CSS transition).
- **Initial load animation** (`initialLoadAnimation` default true):
  - Logo: `scale:0->1` (`duration:0.6`).
  - Nav bar container: `width:0->auto` (`duration:0.6`).
- **Responsive**: re-runs `layout()` on `resize` and after font loading (recalculates each circle size).
- **Props**:
  - `logo`, `logoAlt`
  - `items`: `{label, href, ariaLabel}[]`
  - `activeHref` (highlights a small dot below the current item)
  - `className`, `ease` (default `'power3.easeOut'`)
  - `baseColor` (background, default `#fff`), `pillColor` (pill background, default `#060010`), `hoveredPillTextColor` (hover text color), `pillTextColor` (defaults to `baseColor`)
  - `onMobileMenuClick`, `initialLoadAnimation`
- **CSS variables**: computed via `cssVars` to set `--base`, `--pill-bg`, `--hover-text`, `--pill-text` etc.
- **Dependencies**: `gsap`.
- **Accessibility**: MUST respond to `prefers-reduced-motion`; when matched, skip animation and show end state directly.

---

### 14. ProfileCard – 3D Tilt Card

**ProfileCard** (3D tilt interactive card with lighting/gradients/avatar/user info)

- **Purpose**: On mouse move/hover, dynamically changes the card's `rotateX/rotateY`, background gradient position, glare intensity etc. based on pointer position, simulating a 3D tilt effect. Supports avatar, username, title, status, and contact button.
- **Core logic** (pointer tracking):
  - Listens to `pointermove`: computes mouse offset relative to the card's top-left corner, converts to percentage position, updates CSS variables `--pointer-x/y`, `--pointer-from-center/top/left`, `--rotate-x/y`, etc.
  - These variables drive CSS background gradient, rotation, and lighting changes (rotation formula: `--rotate-x = -(centerX/5)deg`, `--rotate-y = centerY/4deg`).
  - `pointerenter` clears smooth animation and activates directly; `pointerleave` triggers smooth animation (`createSmoothAnimation`) to transition pointer position back to center, restoring initial state.
- **Visual elements**:
  - `--behind-gradient`: multi-layer radial/conic gradient background, dynamically changes based on `--card-opacity` (becomes 1 on hover) and pointer position.
  - `--inner-gradient`: internal semi-transparent gradient overlay.
  - `.pc-shine`: uses `mask-image` (icon pattern) with rainbow stripe animation for a holographic lighting effect; contrast enhanced on hover.
  - `.pc-glare`: radial gradient highlight based on pointer position.
  - Avatar opacity changes based on `--pointer-from-center`, with a blurred mask underneath.
- **Props**:
  - `avatarUrl`, `iconUrl`, `grainUrl`, `miniAvatarUrl`
  - `name`, `title`, `handle`, `status`, `contactText`
  - `showUserInfo`, `showBehindGradient`, `enableTilt`, `className`
  - `behindGradient`, `innerGradient` (can override default gradients)
- **Animation**: on initial load, smoothly transitions pointer from (width-70, 60) to center (`INITIAL_DURATION: 1500ms`), using `easeInOutCubic`.
- **Mobile**: responsive layout; card height, font, button size scale down with screen.
- **Accessibility**: MUST respond to `prefers-reduced-motion`; when matched, skip initial load animation and 3D tilt effect, show end state directly.
- **Dependencies**: No third-party libs (pure CSS + native JS/TS).

---

### 15. RollingGallery – 3D Cylinder Gallery

**RollingGallery** (3D cylinder gallery, drag rotation / auto rotation)

- **Purpose**: Arranges images on a cylindrical surface. Supports mouse drag rotation, auto-rotation, and pause on hover. Gradient masks on left/right edges.
- **Core geometry**: Cylinder radius `cylinderWidth/(2*PI)`, angular spacing per image `360/REFERENCE_FACE_COUNT_SPACING` (constant 10), width `faceWidth = (cylinderWidth/10)*1.5`. Each image absolutely positioned, `transform: rotateY(angle) translateZ(radius)`.
- **Animation / interaction**:
  - Uses `motion-v` `Motion` component, `animate.rotateY` drives rotation, `transition` duration 0 while dragging, `duration:0.8, ease:'easeOut'` on release.
  - Drag: listens to `mousedown` to record starting rotation value, `mousemove` increment multiplied by `DRAG_FACTOR(0.15)`, updates `rotateY`.
  - On release, computes velocity increment (`deltaX * MOMENTUM_FACTOR(0.05)`) and applies it.
  - Auto-rotation: `setInterval` subtracts `360/10` degrees every 2 seconds, stops on drag or hover pause.
- **Props**:
  - `autoplay` (bool, false) -- auto rotation
  - `pauseOnHover` (bool, false) -- pause auto-rotation on hover
  - `images` (string[]) -- image URL array; if fewer than 10, repeat-fills to 10
- **Loading handling**: Shows gray placeholder faces during image load; uses default placeholder image on load failure.
- **Other**:
  - Responds to window size: `isScreenSizeSm` controls `cylinderWidth` (small screen 1100, large screen 1800), triggers style recalculation.
  - Style cache `Map` for performance, capped at size 50.
  - Semi-transparent gradient masks on left and right (`from-transparent to-[#0b0b0b]`).
- **Dependencies**: `motion-v`.
- **Accessibility**: MUST respond to `prefers-reduced-motion`; when matched, skip animation and show end state directly.

---

### 16. ScrollStack – Scroll Card Stack

**ScrollStack** (Scroll card stack, Lenis smooth scroll + dynamic transforms)

- **Purpose**: On vertical scroll, cards stack/scale/rotate/blur sequentially, ultimately pinning at the top to form a “stack”. Supports smooth scrolling (Lenis).
- **Core logic**:
  - Uses `Lenis` for smooth scrolling; listens to `scroll` events to drive each card's `transform` (`translateY`, `scale`, `rotate`) and `filter.blur`.
  - Progress computed independently per card:
    - Trigger point: `triggerStart = cardTop - stackPositionPx - itemStackDistance * i`
    - Scale end point: `triggerEnd = cardTop - scaleEndPositionPx`
    - Scale progress `scaleProgress = clamp((scrollTop - triggerStart)/(triggerEnd - triggerStart), 0, 1)`
    - Target scale `targetScale = baseScale + i * itemScale`, current scale `scale = 1 - scaleProgress*(1 - targetScale)`
    - Rotation `rotation = rotationAmount * i * scaleProgress` (if `rotationAmount` > 0)
    - Blur: determines current top card index `topCardIndex`; cards below use depth `depth = topCardIndex - i`, blur `blur = depth * blurAmount` (if `blurAmount` > 0)
    - Vertical displacement `translateY`:
      - When `scrollTop` is within `[pinStart, pinEnd]`: `translateY = scrollTop - cardTop + stackPositionPx + itemStackDistance * i`
      - If `scrollTop > pinEnd`: fixed to `pinEnd - cardTop + stackPositionPx + itemStackDistance * i`
  - Fires `onStackComplete` when the last card enters the pin region.
- **Props**:
  - `itemDistance` (number, 100) -- card spacing (px)
  - `itemScale` (number, 0.03) -- target scale increment per card (final scale = `baseScale + i * itemScale`)
  - `itemStackDistance` (number, 30) -- relative displacement offset factor when stacking
  - `stackPosition` (string, '20%') -- viewport position where the first card begins stacking (relative to viewport)
  - `scaleEndPosition` (string, '10%') -- scale animation end position
  - `baseScale` (number, 0.85) -- base scale in final stacked state
  - `scaleDuration` (number, 0.5) -- not directly used, but reserved
  - `rotationAmount` (number, 0) -- rotation angle (degrees)
  - `blurAmount` (number, 0) -- blur intensity (px)
  - `onStackComplete` (function) -- callback when stacking completes
- **Component structure**:
  - `ScrollStack` outer `div` (scroll container), inner `div.scroll-stack-inner` (contains `slot` and a trailing empty element `.scroll-stack-end` as boundary).
  - `ScrollStackItem` (child component, each card): card content passed via default slot; fixed styles (`relative w-full h-80 my-8 p-12 rounded-[40px]`), sets `will-change`, `backface-visibility`, `transform-origin: top center`. Props: `className` (string, `''`), `style` (CSSProperties, `{}`), `index` (number, required, current card index used to calculate stack position and transform parameters).
- **Dependencies**: `lenis`.
- **Accessibility**: MUST respond to `prefers-reduced-motion`; when matched, skip animation and show end state directly.

---

### 17. SpotlightCard – Mouse-Follow Spotlight

**SpotlightCard** (Mouse-follow spotlight card, focus/hover highlight)

- **Purpose**: On mouse move inside the card, displays a circular radial gradient highlight at the cursor position (`radial-gradient(circle at x y, spotlightColor, transparent 80%)`). On focus, the highlight is fixed and holds `opacity:0.6`; same on hover.
- **Structure**: Outer `div` (`relative rounded-3xl border overflow-hidden p-8`), inner absolutely positioned `div` (`pointer-events-none`) for the spotlight glow, visibility controlled via `opacity`.
- **Interaction**:
  - `mousemove`: updates `position.x/y` to mouse offset relative to card top-left.
  - `mouseenter`: sets `opacity = 0.6`.
  - `mouseleave`: sets `opacity = 0`.
  - `focus`: sets `isFocused = true`, `opacity = 0.6` (`mousemove` stops updating position, holds last or default position).
  - `blur`: resets `isFocused = false`, `opacity = 0`.
- **Props**: `className` (string), `spotlightColor` (default `rgba(255,255,255,0.25)`).
- **Accessibility**: MUST respond to `prefers-reduced-motion`; when matched, disable spotlight follow effect, retain static styling only.
- **Dependencies**: None.

---

### 18. Stack – Draggable Card Stack

**Stack** (Draggable card stack, drag-flick sends to bottom, spring animation)

- **Purpose**: Displays multiple cards stacked, each with random rotation offset and per-layer scale. Supports dragging any card; if drag exceeds threshold (`sensitivity`), the card is moved to the bottom of the stack (`sendToBack`), otherwise it springs back. During drag, 3D tilt follows (`rotateX/Y` mapped from drag displacement).
- **Core animation (motion-v)**:
  - Each card uses `Motion` component, absolute positioning, `drag` enabled, `dragConstraints` restricted to container.
  - Inner child `Motion` handles stack visuals: in `animate`, `rotateZ` is based on the card's reverse index in the array (higher on top, range `0~4*layerCount`), plus random offset (if `randomRotation`); `scale` similarly decrements per layer (`1 + index*0.06 - total*0.06`).
  - While dragging: tracks `x`/`y` values (`useMotionValue`), `rotateX`/`rotateY` mapped via `useTransform`: `y:[-100,100] -> [60,-60]`, `x:[-100,100] -> [-60,60]`.
  - After drag ends: if `Math.abs(offset.x) > sensitivity` or `Math.abs(offset.y) > sensitivity`, moves card to front of array (`cards.value` reorder), triggering re-render (auto-updates z-index and animation); otherwise resets `x,y` to zero.
- **Interaction details**:
  - Container sets `perspective:600`, each card absolutely positioned.
  - Child cards have rounded corners, borders, image overlay.
  - Optional `sendToBackOnClick`: moves card to bottom on click (uses `@click` conditional rendering; note potential drag conflict risk -- component handles drag-flick via `onDragEnd`, click invokes `sendToBack` via inner `Motion` `@click` only when `sendToBackOnClick` is true).
- **Props**:
  - `cardsData`: `{id, img}[]` (required, can override default images)
  - `cardDimensions`: `{width, height}` (default 208x208)
  - `randomRotation` (bool, false) -- whether to add random rotation offset (+-5deg)
  - `sensitivity` (number, 200) -- drag-flick threshold (px)
  - `sendToBackOnClick` (bool, false) -- move card to bottom on click
  - `animationConfig`: `{stiffness, damping}` (default 260, 20) for spring animation
- **Dependencies**: `motion-v`.
- **Accessibility**: MUST respond to `prefers-reduced-motion`; when matched, skip animation and show end state directly.

---

### 19. StaggeredMenu – Full-Screen Staggered Side Menu

**StaggeredMenu** (Full-screen staggered side menu, GSAP enter/exit animations)

- **Purpose**: Opens/closes a side menu (left or right) on button click. Menu items appear/disappear with staggered layering, including a main menu list, social links, item numbering, and layered background color blocks.
- **Animation mechanism (GSAP)**:
  - Pre-creates multiple “prelayer” absolutely positioned layers (generated from `colors`, defaults to first 4 with the middle one removed), with initial `xPercent` offset (left=-100, right=100).
  - Menu panel (`panelRef`) also initially offset.
  - Open timeline `buildOpenTimeline`:
    - Each prelayer slides in sequentially (`xPercent:0`, stagger 0.07s).
    - Panel slides in (`duration:0.65`, easing `power4.out`).
    - Menu item labels (`.sm-panel-itemLabel`) animate from `yPercent:140, rotate:10` to 0 (`duration:1`, stagger 0.1s).
    - Item numbers (pseudo-element `--sm-num-opacity`) from 0 to 1 (stagger 0.08s).
    - Social title and links fade in and slide up sequentially (`opacity:1, y:0`, stagger 0.08s).
  - Close: applies `xPercent` back to offset values for all prelayers and panel (`duration:0.32`, easing `power3.in`), then resets child element state.
- **Button interaction**:
  - Hamburger icon: two lines (horizontal and vertical) rotate to form an “X” -- horizontal line rotates 45deg, vertical line rotates -45deg (open); on close, horizontal returns to 0deg, vertical returns to 90deg.
  - Button text “Menu”/”Close” changes via `textLines` array (initial `['Menu','Close']`), GSAP animates `yPercent` to simulate scroll-switching.
  - Button color configurable: `menuButtonColor` defaults to `#fff`, `openMenuButtonColor` defaults to `#fff`; if `changeMenuColorOnOpen` is true, color changes after a 0.18s delay on open.
- **Component structure**:
  - `preLayersRef` container holds multiple `.sm-prelayer` elements (absolute positioning, solid background color, simulates layered background).
  - Menu panel contains `.sm-panel-inner`, which holds the main list (`ul`) and social area.
  - Item numbering via CSS `counter` + pseudo-element `::after`, content `counter(smItem, decimal-leading-zero)`, opacity controlled by CSS variable `--sm-num-opacity`.
- **Props**:
  - `position` ('left'|'right', default 'right')
  - `colors` (string[], default `['#9EF2B2','#27FF64']`) -- prelayer background color array
  - `items` (StaggeredMenuItem[]) -- menu items (`{label, ariaLabel, link}`)
  - `socialItems` (StaggeredMenuSocialItem[]) -- social links (`{label, link}`)
  - `displaySocials` (bool, true)
  - `displayItemNumbering` (bool, true)
  - `className`, `logoUrl`, `menuButtonColor`, `openMenuButtonColor`, `accentColor`, `changeMenuColorOnOpen` (bool, true)
  - `onMenuOpen`, `onMenuClose` callbacks
- **Responsive**: at `max-width:1024px`, panel width is 100%, logo image color inverted.
- **Dependencies**: `gsap`.
- **Accessibility**: MUST respond to `prefers-reduced-motion`; when matched, skip animation and show end state directly.

---

### 20. Stepper – Step Wizard

**Stepper** (Step wizard, spring-animated step transitions + step indicator)

- **Purpose**: Multi-step form/wizard with step indicators (circles with sequence number / checkmark / current indicator dot), horizontal slide in/out animation for content area, dynamic container height, and content area collapse on completion.
- **Core animation (motion-v)**:
  - Step connector lines: horizontal line width between completed steps animates from 0 to 100%, color changes from gray to green (`backgroundColor:#52525b -> #27ff64`), using spring transition (`type:'spring',stiffness:100,damping:15`).
  - Checkmark path drawing inside step indicator (`pathLength` from 0 to 1, `opacity` 0 to 1).
  - Content area: outer `Motion` dynamically changes parent container height (`parentHeight`) based on actual content height (`contentRef.offsetHeight`), using spring transition (`stiffness:200,damping:25`); height becomes 0 on completion.
  - Content switching: uses `AnimatePresence` + inner `Motion`; direction determines `initial.x` and `exit.x` (forward: enter from -100% to 0, exit from 0 to 50%; backward: enter from 100% to 0, exit from 0 to -50%), transition `type:'tween',duration:0.4`.
- **Interaction logic**:
  - Clicking a step indicator (if `disableStepIndicators` is not set and not completed) switches steps, setting direction based on whether the clicked step is greater or less than the current step.
  - “Back” button is disabled only on the first step (hidden or grayed out); “Next”/”Finish” button shows different text based on whether it is the last step; clicking finish sets `isCompleted=true`, collapsing the content area height.
  - Supports custom step indicator component (`renderStepIndicator`), receiving `step,currentStep,onStepClick`.
- **Props**:
  - `initialStep` (number, 1)
  - `onStepChange`, `onFinalStepCompleted`
  - `stepCircleContainerClassName`, `stepContainerClassName`, `contentClassName`, `footerClassName`
  - `backButtonProps`, `nextButtonProps` (HTML attributes object)
  - `backButtonText` (string, 'Back'), `nextButtonText` (string, 'Continue')
  - `disableStepIndicators` (bool, false)
  - `renderStepIndicator` (Component)
  - `lockOnComplete` (bool, true) -- whether to prevent clicking step indicators after completion
- **Child component communication**: Step content is passed via default slot, each direct child element corresponds to one step. Internally uses `slots.default?.()` to get a VNode array, renders the step at index `currentStep - 1`; remaining steps stay mounted but hidden (paired with `<AnimatePresence>` for enter/exit animation transitions).
- **Dynamic sizing**: Content area height measured via `contentRef` drives the parent container height, ensuring smooth container resize during content switching.
- **Dependencies**: `motion-v`.
- **Accessibility**: MUST respond to `prefers-reduced-motion`; when matched, skip animation and show end state directly.

---

### 21. TiltedCard – 3D Tilt Card (with Tooltip)

**TiltedCard** (3D tilt card, mouse-follow rotation + hover scale + following tooltip)

- **Purpose**: Card produces 3D rotation (`rotateX`/`rotateY`) based on mouse position, scales up on hover (`scale`), and displays a floating tooltip (`figcaption`) that follows the mouse. Supports optional overlay content.
- **Structure**: Outer `figure` sets `perspective:800px`, inner `Motion` (image container) applies `rotateX`/`rotateY`/`scale` transforms, image absolutely positioned; tooltip absolutely positioned, computes position from mouse coordinates and follows; overlay `slot` optional, applies `translateZ(30px)`.
- **Interaction logic** (based on `mousemove`/`mouseenter`/`mouseleave`):
  - `mousemove`: computes rotation angles from mouse offset relative to container center (`rotationX = (offsetY/(height/2)) * -rotateAmplitude`, `rotationY = (offsetX/(width/2)) * rotateAmplitude`); also updates tooltip `x/y` to mouse coordinates, and computes `rotate` value from vertical velocity (`rotateFigcaption = -velocityY * 0.6`).
  - `mouseenter`: `scale` enlarges to `scaleOnHover`, tooltip `opacity` becomes 1.
  - `mouseleave`: all values zero out (`rotateX/Y=0`, `scale=1`, `opacity=0`, `rotateFigcaption=0`).
- **Animation**: Uses `motion-v` `Motion` component, transitions are `spring` (`damping:30, stiffness:100, mass:2` for card; tooltip `stiffness:350`).
- **Props**:
  - `imageSrc`, `altText`, `captionText`
  - `containerHeight/Width`, `imageHeight/Width`
  - `scaleOnHover` (1.1)
  - `rotateAmplitude` (14) -- max rotation angle
  - `showMobileWarning` (true)
  - `showTooltip` (true)
  - `displayOverlayContent` (false) + `#overlay` slot
- **Responsive**: On mobile, shows warning text (`sm:hidden`); tooltip only displays on desktop.
- **Loading handling**: On image load failure, displays `altText` placeholder; can show skeleton screen during loading.
- **Dependencies**: `motion-v`.
- **Accessibility**: MUST respond to `prefers-reduced-motion`; when matched, skip animation and show end state directly.

---
