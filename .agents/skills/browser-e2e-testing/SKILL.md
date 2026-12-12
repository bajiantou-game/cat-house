---
name: browser-e2e-testing
description: Use when verifying a real web app in a browser with Playwright, including multi-step forms, responsive layouts, visual screenshots, console errors, and regression testing.
---

# Browser E2E Testing — Survey Website

Project-adapted workflow based on Anthropic's public `webapp-testing` skill and Currents.dev's Playwright best-practices skill. This is a concise project guide, not a copy of either upstream repository.

## Primary goal
Prove that the survey works for a real respondent. Do not report a button or workflow as working until it has been exercised in a browser.

## Survey test matrix
Test at least:
- consent and anonymous-participation explanation appears before the questions;
- all 20 approved questions appear in the correct order and wording;
- each question's input type matches its answer design;
- required and optional questions behave as specified;
- next/back navigation works;
- answers remain selected when navigating backward and forward;
- progress indicator is accurate;
- validation messages are understandable and associated with controls;
- submit cannot be triggered twice accidentally;
- success state appears only after the server confirms a successful save;
- failed network submission preserves answers and offers retry;
- mobile viewport supports all controls and no horizontal overflow;
- keyboard navigation can reach and operate every control.

## Playwright workflow
1. Start the app and confirm the local URL.
2. Navigate to the running page and wait for the app to settle.
3. Capture a full-page screenshot and inspect the rendered DOM.
4. Discover selectors from the actual page; prefer role/name/label selectors.
5. Exercise the real respondent journey.
6. Capture screenshots at desktop and mobile sizes.
7. Check browser console and failed network requests.
8. Record test results, including failures and untested areas.

## Example (TypeScript)
```ts
import { test, expect } from "@playwright/test";

test("respondent can complete the survey", async ({ page }) => {
  await page.setViewportSize({ width: 1440, height: 900 });
  await page.goto("http://localhost:5173");
  await expect(page.getByText(/匿名|自愿/)).toBeVisible();

  // Use actual accessible labels and question wording from the rendered page.
  await page.getByRole("button", { name: /开始|参与/ }).click();

  // Exercise a representative question and navigation.
  const firstChoice = page.getByRole("radio").first();
  await firstChoice.check();
  await page.getByRole("button", { name: /下一题/ }).click();
  await page.getByRole("button", { name: /上一题/ }).click();
  await expect(firstChoice).toBeChecked();
});
```

Adapt selectors only after inspecting the live page. Do not invent selectors or assume a test passed because the script was written.

## Visual regression
- Capture consistent viewport screenshots.
- Compare the same browser, viewport, device scale factor, fonts, and test data.
- Review differences manually; dynamic canvases may need deterministic seeds or region masking.
- Do not mask the entire hero or important form content to hide regressions.

## Failure reporting
Report: browser/version, viewport, route, reproduction steps, expected behavior, actual behavior, console/network evidence, screenshot, severity, and whether the issue was reproduced.
