---
name: lunders-cinematic-3d
description: Build believable, premium, accessible cinematic 3D scenes for LUNDER'S, including the opening sequence, hero scenes, product showcases, transitions, and product viewers.
---
# LUNDER'S Cinematic 3D

## Visual quality
- Prefer real, optimized GLB/GLTF assets supplied or approved for the project.
- Use physically based materials, controlled studio lighting, believable reflections, and intentional camera composition.
- Do not use meaningless floating shapes or low-quality placeholder models as final brand visuals.
- Keep camera movement smooth, restrained, and purposeful.

## Narrative sequence
When the Master Project Prompt calls for the cinematic introduction, use this story structure:
1. The Awakening.
2. The Machine.
3. The Creation.
4. The Product Universe.
5. Enter the Studio.

Do not force this sequence into unrelated pages or delay shopping unnecessarily.

## Performance
- Lazy-load each 3D scene and its dependencies.
- Do not load 3D libraries on pages that do not need them.
- Use demand-based rendering when appropriate.
- Reduce device pixel ratio and asset quality on mobile.
- Reuse geometry, materials, and textures.
- Dispose of unused GPU resources.
- Provide a static or image fallback for unsupported devices and reduced-motion users.

## Accessibility and control
- Respect prefers-reduced-motion.
- Make the introduction skippable.
- Keep navigation and shopping usable if WebGL fails.
- Provide keyboard-accessible controls and a non-3D alternative.
- Avoid sound autoplay.

## Completion
Test loading, fallback, skip behavior, resizing, mobile behavior, and cleanup. Record asset sources and licenses.