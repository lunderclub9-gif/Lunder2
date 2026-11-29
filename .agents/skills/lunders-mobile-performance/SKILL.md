---
name: lunders-mobile-performance
description: Optimize LUNDER'S for mobile devices, modest Android hardware, and slow networks across responsive UI, images, fonts, JavaScript, 3D, animation, and Core Web Vitals.
---
# Mobile Performance

## Design and loading
- Use mobile-first responsive layouts.
- Optimize images with responsive dimensions and modern formats supported by the stack.
- Avoid shipping desktop-sized images to small screens.
- Subset and load fonts efficiently.
- Reduce JavaScript and use route/component code splitting.
- Lazy-load non-critical images, sections, and 3D assets.
- Avoid heavy background video and unnecessary third-party scripts.
- Reserve media dimensions to prevent layout shift.

## Interaction
- Keep navigation, product browsing, forms, and checkout usable on touch devices.
- Reduce or simplify motion on small or constrained devices.
- Ensure loading and error states remain understandable on slow connections.

## Measurement
- Use Lighthouse or equivalent when available.
- Inspect Core Web Vitals, bundle size, image weight, and network waterfall.
- Test representative mobile viewport sizes and throttled network conditions.
- Record device/browser and test conditions.

## Rule
Do not claim the site performs well on a real Android device unless it has been tested on that device. Provide fallbacks when hardware capability is unknown.