# Sample Bug Reports

## BUG-01: Submit button remains disabled after correcting invalid input
- **Severity:** Medium
- **Environment:** Android 14 / Chrome Mobile (Samsung Galaxy S21 Ultra)
- **Steps to Reproduce:**
  1. Open the tracking/inquiry form.
  2. Enter an invalid reference code and tap Submit (error appears).
  3. Replace with a valid code.
- **Expected Result:** Submit button re-enables and sends the request.
- **Actual Result:** Button stays disabled until page reload.
- **DevTools Notes:** No network request fired on second tap; check client state reset.

## BUG-02: Gallery card overlaps CTA on narrow screens
- **Severity:** Low
- **Environment:** Windows 11 / Edge (resized to 375px) & Android Chrome
- **Steps to Reproduce:**
  1. Navigate to a multi-category showcase page.
  2. Resize viewport below 400px.
- **Expected Result:** Cards stack cleanly with spacing above action link.
- **Actual Result:** Image container clips the bottom link slightly.
