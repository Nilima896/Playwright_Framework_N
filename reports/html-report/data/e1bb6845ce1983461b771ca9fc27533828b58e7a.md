# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: CheckoutPageTest\checkout.spec.js >> Checkout Module @regression >> TC_CHECKOUT_CANCEL: cancel on info step returns to cart
- Location: tests\CheckoutPageTest\checkout.spec.js:74:3

# Error details

```
Test timeout of 30000ms exceeded while running "beforeEach" hook.
```

```
TimeoutError: page.goto: Timeout 30000ms exceeded.
Call log:
  - navigating to "https://www.saucedemo.com/", waiting until "domcontentloaded"

```

# Test source

```ts
  1   | import { logger } from "../utils/logging/logger.js";
  2   | import { test, expect } from "@playwright/test";
  3   | 
  4   | /**
  5   |  * BasePage - parent class for all Page Objects.
  6   |  * Contains reusable, generic wrappers around Playwright actions
  7   |  * so that child pages stay clean and DRY.
  8   |  */
  9   | class BasePage {
  10  |   /**
  11  |    * @param {import('@playwright/test').Page} page
  12  |    */
  13  |   constructor(page) {
  14  |     this.page = page;
  15  |   }
  16  | 
  17  |   /* ===== NAVIGATION ===== */
  18  | 
  19  |   /**
  20  |    * @author Ranjeet
  21  |    * Navigate to a relative or absolute path.
  22  |    * @param {string} path
  23  |    */
  24  |   async goto(path = "/", options = {}) {
  25  | 
> 26  |     await this.page.goto(path, {
      |                     ^ TimeoutError: page.goto: Timeout 30000ms exceeded.
  27  |       waitUntil: "domcontentloaded",
  28  |       ...options
  29  |     });
  30  | 
  31  |     logger.info(`Navigated to: ${this.page.url()}`);
  32  |   }
  33  | 
  34  |   /** Reload the current page. */
  35  |   async reload() {
  36  |     await this.page.reload();
  37  |     logger.info(`Reloaded page: ${this.page.url()}`);
  38  |   }
  39  | 
  40  |   /** Go back in browser history. */
  41  |   async goBack() {
  42  |     await this.page.goBack();
  43  |     logger.info(`Went back to: ${this.page.url()}`);
  44  |   }
  45  | 
  46  |   /** Go forward in browser history. */
  47  |   async goForward() {
  48  |     await this.page.goForward();
  49  |     logger.info(`Went forward to: ${this.page.url()}`);
  50  |   }
  51  | 
  52  |   /* ===== CORE INTERACTIONS ===== */
  53  | 
  54  |   /**
  55  |    * Click an element identified by a locator string or Locator.
  56  |    * @param {string|import('@playwright/test').Locator} locator
  57  |    */
  58  |   async click(locator) {
  59  |     const element = this._resolve(locator);
  60  | 
  61  |     await element.waitFor({ state: "visible" });
  62  |     await element.click();
  63  |     logger.info(`Clicked on: ${this._describe(locator)}`);
  64  |   }
  65  | 
  66  |   /**
  67  |    * Force-click an element (bypasses actionability checks).
  68  |    * @param {string|import('@playwright/test').Locator} locator
  69  |    */
  70  |   async forceClick(locator) {
  71  |     await this._resolve(locator).click({ force: true });
  72  |     logger.info(`Force-clicked on: ${this._describe(locator)}`);
  73  |   }
  74  | 
  75  |   /**
  76  |    * Double-click an element.
  77  |    * @param {string|import('@playwright/test').Locator} locator
  78  |    */
  79  |   async doubleClick(locator) {
  80  |     await this._resolve(locator).dblclick();
  81  |     logger.info(`Double-clicked on: ${this._describe(locator)}`);
  82  |   }
  83  | 
  84  |   /**
  85  |    * Right-click (context menu) an element.
  86  |    * @param {string|import('@playwright/test').Locator} locator
  87  |    */
  88  |   async rightClick(locator) {
  89  |     await this._resolve(locator).click({ button: "right" });
  90  |     logger.info(`Right-clicked on: ${this._describe(locator)}`);
  91  |   }
  92  | 
  93  |   /**
  94  |    * Type text character-by-character (simulates real typing).
  95  |    * @param {string|import('@playwright/test').Locator} locator
  96  |    * @param {string} text
  97  |    * @param {number} delay ms between keystrokes
  98  |    */
  99  |   async type(locator, text, delay = 50) {
  100 |     await this._resolve(locator).pressSequentially(text, { delay });
  101 |     logger.info(`Typed text into: ${this._describe(locator)}`);
  102 |   }
  103 | 
  104 |   /**
  105 |    * Clear an input field.
  106 |    * @param {string|import('@playwright/test').Locator} locator
  107 |    */
  108 |   async clear(locator) {
  109 |     await this._resolve(locator).clear();
  110 |     logger.info(`Cleared field: ${this._describe(locator)}`);
  111 |   }
  112 | 
  113 |   /**
  114 |    * Press a keyboard key on an element (e.g. 'Enter', 'Tab').
  115 |    * @param {string|import('@playwright/test').Locator} locator
  116 |    * @param {string} key
  117 |    */
  118 |   async pressKey(locator, key) {
  119 |     await this._resolve(locator).press(key);
  120 |     logger.info(`Pressed ${key} on: ${this._describe(locator)}`);
  121 |   }
  122 | 
  123 |   /**
  124 |    * Hover over an element.
  125 |    * @param {string|import('@playwright/test').Locator} locator
  126 |    */
```