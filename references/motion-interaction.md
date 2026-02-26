# Motion & Interaction Design

## Table of Contents
- [Animation Principles](#animation-principles)
- [Timing and Easing](#timing-and-easing)
- [Micro-Interactions](#micro-interactions)
- [Page Transitions](#page-transitions)
- [Scroll Animations](#scroll-animations)
- [3D and Spatial UI](#3d-and-spatial-ui)
- [Implementation by Framework](#implementation-by-framework)
- [Performance](#performance)
- [Anti-Patterns](#anti-patterns)
- [Checklist](#checklist)

## Animation Principles

### Purpose-Driven Motion
Every animation must serve one of these purposes:
1. **Feedback**: Confirm user action (button press, form submit)
2. **Orientation**: Show where something came from / goes to (page transition, modal open)
3. **Focus**: Draw attention to important changes (notification, error)
4. **Delight**: Add personality (loading animation, success celebration) — use sparingly

### Disney's 12 Principles (Adapted for UI)
Most relevant for digital interfaces:
- **Ease in/out**: Natural acceleration and deceleration
- **Anticipation**: Subtle wind-up before action (button press down before click)
- **Follow-through**: Element continues slightly past target then settles
- **Secondary action**: Supporting animations reinforce primary (icon bounces while text fades in)
- **Staging**: Clear what's being animated, remove distractions

### Hierarchy of Motion
1. State transitions (hover, focus, active) — most common, most subtle
2. Component animations (dropdown open, toast appear) — medium
3. Page transitions (route change, view switch) — most dramatic, least frequent

## Timing and Easing

### Duration Guidelines
| Type | Duration | Use Case |
|------|----------|----------|
| Instant | 0-100ms | Hover color change, opacity toggle |
| Fast | 100-200ms | Button press, tooltip show, small transforms |
| Normal | 200-300ms | Dropdown open, card flip, accordion expand |
| Slow | 300-500ms | Page transition, modal open, layout shift |
| Deliberate | 500ms+ | Complex orchestrated sequences, loading reveals |

### Easing Curves
```css
/* Standard — most interactions */
--ease-default: cubic-bezier(0.4, 0, 0.2, 1);

/* Decelerate — elements entering (slide in, fade in) */
--ease-out: cubic-bezier(0, 0, 0.2, 1);

/* Accelerate — elements leaving (slide out, fade out) */
--ease-in: cubic-bezier(0.4, 0, 1, 1);

/* Emphasized — dramatic, bouncy entrance */
--ease-emphasized: cubic-bezier(0.2, 0, 0, 1);

/* Spring — organic, lively feel */
--ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);

/* Linear — progress bars, looping animations */
--ease-linear: linear;
```

### Rules
- **Enter**: Ease-out (decelerate into view)
- **Exit**: Ease-in (accelerate out of view)
- **Move**: Ease-in-out (smooth both ends)
- **Larger distance = longer duration**: Scale duration with travel distance

## Micro-Interactions

### Button States
```css
.button {
  transition: all 150ms var(--ease-default);
}
.button:hover { transform: translateY(-1px); box-shadow: var(--shadow-md); }
.button:active { transform: translateY(0); box-shadow: var(--shadow-sm); }
```

### Toggle Switch
```css
.toggle-thumb {
  transition: transform 200ms var(--ease-spring);
}
.toggle[data-state="checked"] .toggle-thumb {
  transform: translateX(20px);
}
```

### Loading States
- **Skeleton screens**: Gray shapes mimicking content layout
- **Spinner**: For unknown duration (< 3s expected)
- **Progress bar**: When completion percentage is known
- **Optimistic UI**: Show result immediately, revert on failure

### Toast Notification
```
Enter: Slide up from bottom + fade in (300ms ease-out)
Stay: 3-5 seconds
Exit: Fade out + slide down (200ms ease-in)
```

### Input Validation
```css
.input-error {
  animation: shake 400ms var(--ease-default);
  border-color: var(--color-error);
}
@keyframes shake {
  0%, 100% { transform: translateX(0); }
  25% { transform: translateX(-4px); }
  75% { transform: translateX(4px); }
}
```

## Page Transitions

### Shared Element Transitions (View Transitions API)
```css
/* Mark elements that persist across pages */
.card-image { view-transition-name: hero-image; }

::view-transition-old(hero-image) { animation: fade-out 200ms ease-in; }
::view-transition-new(hero-image) { animation: fade-in 300ms ease-out; }
```

### Common Patterns
| Transition | Use Case |
|-----------|----------|
| Crossfade | Default, safe for any navigation |
| Slide (left/right) | Sequential flow (wizard, onboarding) |
| Slide (up) | Modal/sheet opening from bottom |
| Scale + fade | Card expanding to detail view |
| Shared axis | Related content in same hierarchy |

### Route Transitions (React)
```tsx
// Using Framer Motion
<AnimatePresence mode="wait">
  <motion.div
    key={pathname}
    initial={{ opacity: 0, y: 20 }}
    animate={{ opacity: 1, y: 0 }}
    exit={{ opacity: 0, y: -20 }}
    transition={{ duration: 0.2 }}
  >
    {children}
  </motion.div>
</AnimatePresence>
```

## Scroll Animations

### Scroll-Triggered Reveals
```css
/* CSS-only with animation-timeline */
.reveal {
  opacity: 0;
  transform: translateY(20px);
  animation: reveal linear both;
  animation-timeline: view();
  animation-range: entry 0% entry 30%;
}
@keyframes reveal {
  to { opacity: 1; transform: translateY(0); }
}
```

### Intersection Observer (JS)
```typescript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.1 });
```

### Staggered Reveals
Add delay to sequential elements:
```css
.card:nth-child(1) { animation-delay: 0ms; }
.card:nth-child(2) { animation-delay: 75ms; }
.card:nth-child(3) { animation-delay: 150ms; }
```

### Parallax
- **Subtle**: 0.1-0.3 speed ratio (background moves slower)
- **Use sparingly**: Can cause motion sickness
- **CSS-only option**: `background-attachment: fixed`
- **Always respect `prefers-reduced-motion`**

## 3D and Spatial UI

### CSS 3D Transforms
```css
.card-3d {
  perspective: 1000px;
}
.card-3d:hover .card-inner {
  transform: rotateY(10deg) rotateX(-5deg);
  transition: transform 300ms var(--ease-default);
}
```

### Three.js / React Three Fiber
Use for:
- Product visualizers (e-commerce 3D models)
- Interactive backgrounds (particle fields, geometric scenes)
- Data visualization (3D charts, spatial maps)
- Hero sections (floating elements, scroll-driven scenes)

```tsx
// Basic R3F scene
<Canvas>
  <ambientLight intensity={0.5} />
  <directionalLight position={[10, 10, 5]} />
  <mesh>
    <boxGeometry args={[1, 1, 1]} />
    <meshStandardMaterial color="#2563eb" />
  </mesh>
  <OrbitControls enableZoom={false} />
</Canvas>
```

### Spline
No-code 3D tool that exports React components:
```tsx
import Spline from '@splinetool/react-spline';
<Spline scene="https://prod.spline.design/..." />
```

### Performance Rules for 3D
- Keep polygon count < 50K for web
- Use `draco` compression for GLTF models
- Lazy load 3D scenes (not on initial page load)
- Provide 2D fallback for low-end devices
- Test on mobile devices (GPU constraints)

## Implementation by Framework

### CSS-Only (Recommended for simple interactions)
```css
.element {
  transition: transform 200ms ease-out, opacity 200ms ease-out;
}
```

### Framer Motion (React)
```tsx
<motion.div
  initial={{ opacity: 0, scale: 0.95 }}
  animate={{ opacity: 1, scale: 1 }}
  whileHover={{ scale: 1.02 }}
  whileTap={{ scale: 0.98 }}
  transition={{ type: "spring", stiffness: 300, damping: 20 }}
/>
```

### React Native Reanimated
```tsx
const animatedStyle = useAnimatedStyle(() => ({
  transform: [{ scale: withSpring(pressed.value ? 0.95 : 1) }],
}));
```

### GSAP (Complex sequences)
```js
gsap.timeline()
  .from('.hero-title', { y: 40, opacity: 0, duration: 0.6 })
  .from('.hero-subtitle', { y: 30, opacity: 0, duration: 0.5 }, '-=0.3')
  .from('.cta-button', { scale: 0.9, opacity: 0, duration: 0.4 }, '-=0.2');
```

### Lottie (Vector animations)
- Export from After Effects → Bodymovin
- Lightweight JSON animation format
- `lottie-react`, `lottie-react-native`, `lottie-web`

## Performance

### Rules
- **CSS transitions > JS animations** for simple effects
- **will-change**: Apply only to elements about to animate, remove after
- **transform + opacity only**: Avoid animating width, height, top, left (causes layout recalculation)
- **requestAnimationFrame**: Use for JS-driven animations
- **GPU compositing**: `transform: translateZ(0)` to promote to GPU layer (use sparingly)

### Budget
- Animation frame time: < 16ms (60fps) or < 8ms (120fps)
- Total animated elements on screen: < 20 simultaneously
- Complex animations: Precompute, don't calculate during animation

## Anti-Patterns

- **Animation for animation's sake**: Every motion needs a purpose
- **Blocking UI during animation**: User should be able to interact during non-critical animations
- **Inconsistent timing**: Same type of animation should have same duration everywhere
- **Ignoring reduced-motion**: Always implement `prefers-reduced-motion` check
- **Janky scroll animations**: Test on low-end devices, 60fps minimum
- **Animation on page load for everything**: Stagger and limit to above-the-fold content

## Checklist

- [ ] Motion tokens defined (durations + easing curves)
- [ ] Micro-interactions for all interactive states (hover, focus, active)
- [ ] Loading states implemented (skeleton, spinner, or progress)
- [ ] Page transitions defined (if applicable)
- [ ] Scroll animations use Intersection Observer or CSS animation-timeline
- [ ] `prefers-reduced-motion` media query implemented
- [ ] 3D elements lazy loaded with 2D fallback
- [ ] Animation performance: only transform + opacity animated
- [ ] Staggered reveals for lists/grids
- [ ] No animation > 500ms without user control
