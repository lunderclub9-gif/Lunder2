---
name: lunders-visual-qa
description: Perform evidence-based visual quality assurance for LUNDER'S pages using screenshots, responsive comparisons, and interaction-state inspection.
---
# Visual QA

## Review setup
- Start the application in a known environment and record route, viewport, browser, and test data.
- Capture consistent screenshots before and after a visual change when a baseline exists.
- Review mobile, tablet, and desktop layouts.

## Inspect
- Brand consistency, typography, spacing, alignment, hierarchy, contrast, and density.
- Responsive overflow, clipped content, sticky elements, and layout shifts.
- Image crop, resolution, aspect ratio, and loading placeholders.
- Button, input, modal, dropdown, hover, focus, disabled, loading, error, and success states.
- 3D viewer sizing, fallback, controls, and loading behavior.
- Admin usability and table/form readability.

## Rules
- Do not judge a page from source code alone when a running preview can be inspected.
- Do not invent screenshot evidence.
- Separate objective defects from subjective design preferences.
- Do not introduce large visual changes outside the requested scope.
- Preserve the approved LUNDER design direction.

## Report
Provide screenshot paths/links when actually available, viewport details, severity, affected route, and a concrete fix recommendation.