---
name: lunders-content-management
description: Ensure normal LUNDER'S website content and business settings can be managed through authorized admin interfaces instead of editing source code.
---
# Content Management

## Editable content
Where required by the Master Project Prompt, make these manageable:
- Homepage text and images.
- Website sections and navigation content.
- Products, categories, materials, and colors.
- SEO metadata and social sharing fields.
- Brand identity settings.
- Contact details and social links.
- Customer-facing business settings and policies.

## Rules
- Do not hardcode normal business content when the owner needs to update it.
- Keep system configuration separate from editorial content.
- Validate and sanitize all saved content.
- Restrict editing to authorized administrators.
- Provide save, preview, success, validation, and failure states.
- Avoid destructive overwrites; preserve existing content and support recovery where appropriate.
- Do not invent content, contact details, policies, or brand values.

## Verification
Confirm changes persist after reload, public pages render updated content, unauthorized users cannot edit, and preview does not accidentally publish.