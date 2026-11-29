---
name: lunders-custom-orders
description: Build and review custom 3D printing request workflows, reference uploads, manual quotations, request statuses, production tracking, and administrator review.
---
# Custom 3D Printing Requests

## Customer request form
Use only fields approved by the Master Project Prompt. Typical fields may include:
- Full name and phone number.
- Optional email.
- Project title and description.
- Quantity and manually supplied dimensions.
- Preferred material and color.
- Reference images and optional 3D file.
- Additional notes.

Do not impose arbitrary description limits or mandatory fields without checking the approved requirements.

## Upload handling
- Validate size, extension, MIME/signature where practical, and filename on the server.
- Support STL, OBJ, and 3MF only if the actual application can safely store and handle them.
- Treat uploads as references for manual review.
- Do not perform automatic 3D file analysis or automatic pricing.
- Store files privately and use authorized, expiring download access.
- Never execute uploaded files.

## Manual quotation workflow
Support owner-configured statuses, including:
- Received.
- Under review.
- Additional information required.
- Quotation prepared.
- Quotation accepted.
- Quotation declined.
- In production.
- Ready.
- Delivered.
- Cancelled.

Allow authorized administrators to review the request, add private internal notes, prepare a manual quote, and update status. Never expose internal notes to customers.

## Verification
Test valid/invalid submissions, upload limits, unauthorized access, private downloads, quote visibility, status transitions, and duplicate submissions.