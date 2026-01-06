### Summary

Merge GCash and PayMaya handling into `src/payment-methods.html` and remove the Debit/Credit option.

### Changes
- Merged GCash and PayMaya logic into `src/payment-methods.html`:
  - Stores `paymentMethod`, `amount`, and `date` into `localStorage`.
  - Adds a visible `Amount to Pay` display calculated from `paymentInfo.service`.
  - Removes the Debit/Credit option from the payment choices.
- Added testing utilities:
  - `scripts/payment-methods-test.html` — Browser-based test runner that verifies GCash and PayMaya flows and shows PASS/FAIL and details.
  - `scripts/test-payment-methods.js` — Node/jsdom script (requires Node + jsdom) for automated checks.

### How to test
1. Open `scripts/payment-methods-test.html` in a browser and click **Run Tests**. Expect `2/2 passed` and both cards showing PASS.
2. Manually test in browser:
   - Ensure `localStorage.paymentInfo` includes a `service` field (e.g., `Barangay Clearance`).
   - Reload `src/payment-methods.html` and verify the displayed amount matches the service amount.
   - Select **GCash** and **PayMaya** each and click **Continue**: verify redirect to `payment-success.html` and `localStorage.paymentInfo` contains `paymentMethod`, `amount`, and `date`.

### Notes
- I left `payment-gcash.html` and `payment-paymaya.html` untouched for backward compatibility; their logic was consolidated into `payment-methods.html` to simplify the flow.
- If you want me to remove the old standalone pages or add a UI confirmation step before redirect, I can follow up in a separate PR.

### Files changed
- `src/payment-methods.html` ✅
- `scripts/payment-methods-test.html` ✅
- `scripts/test-payment-methods.js` ✅

---

Please review and let me know if you'd like the PR description adjusted before opening the PR on GitHub.