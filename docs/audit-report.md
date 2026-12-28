# Audit: indiapost.gov.in

Tool: PageSpeed Insights (Lighthouse), mobile

Date: 28 December 2026

Scores: Performance 92, Accessibility 97, Best Practices 100, SEO 100

## 1. Small or crowded touch targets
- Evidence: failed accessibility audit
- Priority: Medium. Owner: Front-end
- Fix: make buttons and links larger or add space

## 2. Slow server response
- Evidence: real-user TTFB is 0.9 s
- Priority: Medium. Owner: Back-end
- Fix: use caching and speed up server processing

## 3. Delay before first content
- Evidence: real-user FCP is 1.8 s
- Priority: Low. Owner: Front-end
- Fix: reduce files that block page loading

## 4. Content Security Policy to review
- Evidence: Lighthouse advisory on CSP and XSS
- Priority: Medium. Owner: Security/Back-end
- Fix: check and strengthen the CSP header

## 5. Origin isolation to review
- Evidence: Lighthouse advisory on COOP
- Priority: Low. Owner: Security/Back-end
- Fix: check and set the COOP header

## Limitation
Keyboard-only test not done (no keyboard available).
