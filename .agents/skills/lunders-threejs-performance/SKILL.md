---
name: lunders-threejs-performance
description: Optimize Three.js, WebGL, and React Three Fiber scenes, models, textures, animation loops, and GPU resource usage for desktop and mobile.
---
# Three.js Performance

## Loading strategy
- Lazy-load 3D routes and components.
- Split 3D libraries from ordinary storefront bundles.
- Load only assets required for the visible scene.
- Use compressed and appropriately sized GLB/GLTF, textures, and environment maps when supported by the existing stack.

## Rendering
- Use frameloop="demand" where interaction permits.
- Cap device pixel ratio, especially on mobile.
- Minimize draw calls and material changes.
- Instance repeated geometry where appropriate.
- Reuse geometries, materials, and textures.
- Avoid unnecessary lights, shadows, post-processing, and expensive shaders.
- Avoid continuous animation when the scene is idle.

## Resource lifecycle
- Dispose geometries, materials, textures, render targets, and controls when no longer used.
- Avoid duplicate asset loads and leaked event listeners.
- Handle WebGL context loss and component unmounting safely.

## Mobile
- Test on mid-range Android hardware and throttled networks.
- Provide a static fallback for unsupported or constrained devices.
- Reduce texture resolution, effects, and model complexity based on device capability.

## Verification
Measure before and after where possible. Report bundle impact, load behavior, frame-rate observations, and limitations. Do not claim smooth performance without testing on representative devices.