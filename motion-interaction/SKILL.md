---
name: motion-interaction
description: Use when adding animation, scroll effects, page transitions, micro-interactions, hover states, loading sequences, or interactive signature moments to a website or app. Covers motion principles, one-orchestrated-moment rule, CSS/Framer Motion/GSAP patterns, View Transitions, performance, and reduced-motion support.
---

# Motion and Interaction

Motion explains change or directs attention. If it does neither, remove it.

## 1. Principles

1. **One orchestrated moment per page** (hero load sequence, one scroll story, one reveal). Everything else is quiet.
2. **Respond to the user.** Press, open, expand, confirm, drag, validate: always welcome.
3. **No default decoration.** Do not fade-and-slide every section or lift every card on hover.
4. **Show what changed.** Items entering, leaving, reordering, or updating should animate from/to their real position.
5. **Speed.** UI feedback 120 to 200ms; panels and drawers 200 to 300ms; orchestrated moments 400 to 800ms total. Never block input waiting for animation.

## 2. Easing

Entering: ease-out (`cubic-bezier(0.16, 1, 0.3, 1)`). Exiting: ease-in, shorter. Moving on screen: ease-in-out. Avoid linear except for progress and loops.

## 3. Performance rules

- Animate `transform` and `opacity` only. Never width/height/top/left/margin.
- Use `will-change` sparingly and remove after animation.
- Avoid animating large blurred or filtered layers. Test on a mid-range Android.
- Lazy-load animation libraries; do not ship GSAP for one fade.
- Pause off-screen animations (IntersectionObserver). Cap particle/canvas work.

## 4. Reduced motion (required)

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.01ms !important; animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important; scroll-behavior: auto !important; }
}
```
In JS/Framer Motion use `useReducedMotion()` and swap to instant or opacity-only changes. Essential information must never depend on motion.

## 5. Micro-interaction catalog (use as needed)

- Buttons: pressed scale 0.97, loading spinner replacing label without width change, success check morph.
- Add to cart: item flies/pulses to cart icon, count bumps, toast with Undo.
- Forms: inline validation fade, shake only on submit failure (once), success state confirmation.
- Toggles and tabs: sliding indicator (shared layout animation).
- Accordions/drawers/modals: height or transform transition with focus management.
- Skeleton shimmer for loading; progress bar for route changes.
- Lists: animate insert/remove/reorder (Framer Motion `layout`, `AnimatePresence`).
- Numbers: count-up on KPI changes (once, short), tabular numerals to avoid jitter.
- Hover: change that signals clickability (underline, color, subtle shift); disable hover effects on touch.

## 6. Signature moment ideas (pick one, tied to the client's world)

Typographic hero with kinetic reveal; product rotate/zoom viewer; scroll-driven story with pinned sections (GSAP ScrollTrigger); before/after slider; interactive map or floor-plan hover (real estate); live price/mortgage/shipping calculator; marquee of real client logos; cursor-aware image reveal on portfolio; counter tied to real data.

## 7. Implementation patterns

**CSS only** for hover, focus, simple reveals, scroll-driven animations (`animation-timeline: view()` with fallback).

**Framer Motion** (React):
```tsx
<motion.div initial={{opacity:0,y:12}} animate={{opacity:1,y:0}} transition={{duration:.35,ease:[.16,1,.3,1]}} />
```
Stagger children via `variants` + `staggerChildren: 0.06` for the hero only.

**GSAP + ScrollTrigger** for pinned/scrubbed storytelling; kill triggers on unmount; refresh after images load.

**View Transitions API** for page-to-page and list-to-detail transitions where supported, with graceful fallback to no animation.

**Lottie/Rive** only for purposeful brand illustration; keep files small, lazy-load, provide a static fallback.

## 8. Loading and perceived performance

Skeletons shaped like final content, optimistic UI for quick actions, preload hero image/font, avoid layout shift, progress feedback after 400ms of waiting.

## 9. Anti-patterns

Parallax everywhere, auto-playing carousels, scroll-jacking, long intro splash screens, hover-only critical actions, infinite looping decoration, animation that delays access to content, motion with no reduced-motion fallback.

## 10. Checklist

- [ ] One signature moment; other motion is functional
- [ ] Only transform/opacity animated; 60fps on a mid-range phone
- [ ] Reduced-motion variant implemented and tested
- [ ] Focus management correct on drawers/modals/menus
- [ ] No content hidden until JS animation runs (no-JS and slow-network safe)
