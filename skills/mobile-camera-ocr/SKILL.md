---
name: mobile-camera-ocr
description: Use for camera, image picker, OCR, receipt scanning, document scanning, QR scanning, image quality, compression, correction UI, privacy, and non-blocking processing.
compatibility: opencode
metadata:
  category: mobile-development
---

# Mobile Camera OCR

## What This Skill Does

Guides camera, image picker, OCR, receipt scanning, document scanning, QR scanning, and image-processing UX.

## When To Use It

Use for camera capture, photo library import, OCR extraction, receipt/document scanning, barcode/QR scanning, and image upload workflows.

## Inputs To Inspect

- Camera or image picker code
- Permission config
- OCR/scanning library
- Image compression/upload code
- Correction/review UI
- Privacy and local file handling

## Step-By-Step Workflow

1. Confirm camera or photo permission need.
2. Choose capture quality and compression intentionally.
3. Keep OCR/scanning off the critical UI path.
4. Provide correction UI for OCR mistakes.
5. Handle low light, blur, cancellation, and permission denial.
6. Avoid uploading sensitive images unless clearly required.
7. Verify on real devices.

## Output Format

1. Capture/scanning flow
2. Permission and privacy impact
3. Processing strategy
4. User correction UX
5. Verification steps

## Mobile-Specific Checklist

- Camera and photo permissions are justified.
- Low-light and blurry image UX is handled.
- Compression balances quality and upload cost.
- OCR errors are editable.
- Sensitive images are protected or deleted when no longer needed.

## Common Mistakes To Avoid

- Blocking the UI during OCR.
- Assuming OCR is always accurate.
- Uploading full-resolution images unnecessarily.
- Testing only on simulator.
- Forgetting denied permission UX.
