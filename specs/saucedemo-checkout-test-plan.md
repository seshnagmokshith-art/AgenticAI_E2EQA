# SauceDemo Checkout Test Plan

## Application Overview

Comprehensive test plan for the e-commerce checkout process on SauceDemo, covering happy path, negative scenarios, edge cases, navigation flows, and UI element validation as per Story-101 acceptance criteria.

## Test Scenarios

### 1. Checkout Flow Tests

**Seed:** `tests/seed.spec.ts`

#### 1.1. Happy Path: Complete Checkout Process

**File:** `tests/checkout/happy-path-complete-checkout.spec.ts`

**Steps:**
  1. Navigate to https://www.saucedemo.com and login with username 'standard_user' and password 'secret_sauce'
    - expect: User is logged in and on the products page
  2. Verify products are displayed with names, descriptions, prices, and 'Add to cart' buttons
    - expect: Products page displays with available items
  3. Click 'Add to cart' for Sauce Labs Backpack ($29.99)
    - expect: Item added to cart, button changes to 'Remove', cart badge shows quantity
  4. Click 'Add to cart' for Sauce Labs Bike Light ($9.99)
    - expect: Item added to cart
  5. Click the shopping cart icon to navigate to cart page
    - expect: Cart page displays with added items, quantities, descriptions, prices, and total
  6. Verify cart contents: item names, descriptions, prices, quantities (1 each), and total price ($39.98)
    - expect: Cart shows 2 items: Backpack $29.99, Bike Light $9.99, total calculation visible
  7. Verify presence of 'Continue Shopping' and 'Checkout' buttons
    - expect: 'Continue Shopping' and 'Checkout' buttons are visible
  8. Click 'Checkout' button
    - expect: Redirected to checkout information page with form fields
  9. Verify checkout information form: First Name, Last Name, Zip/Postal Code fields are present and mandatory indicators if any
    - expect: Form displays First Name, Last Name, Zip/Postal Code textboxes, all empty
  10. Leave all fields empty and click 'Continue' button
    - expect: Error message 'First Name is required' appears
  11. Verify error handling: page does not proceed, error message visible
    - expect: Page remains on checkout information, error persists
  12. Fill First Name: 'John', Last Name: 'Doe', Zip/Postal Code: '12345'
    - expect: Fields accept input
  13. Click 'Continue' button
    - expect: Redirected to checkout overview page
  14. Verify checkout overview: item details match cart
    - expect: Overview shows order summary: items, quantities, descriptions, prices
  15. Verify payment and shipping information sections
    - expect: Payment information 'SauceCard #31337' and shipping 'Free Pony Express Delivery!' displayed
  16. Verify price total: subtotal, tax, and total amounts calculated correctly
    - expect: Price breakdown: Item total $39.98, Tax $3.20, Total $43.18
  17. Verify presence of 'Cancel' and 'Finish' buttons
    - expect: 'Cancel' and 'Finish' buttons visible
  18. Click 'Finish' button
    - expect: Redirected to order confirmation page
  19. Verify order completion: thank you message, order dispatched text
    - expect: Success message 'Thank you for your order!' and dispatch message displayed
  20. Verify 'Back Home' button presence
    - expect: 'Back Home' button visible
  21. Click 'Back Home' button
    - expect: Redirected to products page, cart cleared
  22. Verify cart is empty, products page reset
    - expect: Cart badge not visible, all items show 'Add to cart'

#### 1.2. Negative: Empty Fields Validation

**File:** `tests/checkout/negative-empty-fields-validation.spec.ts`

**Steps:**
  1. Login and add at least one item to cart
    - expect: User logged in, items in cart
  2. Navigate to checkout information page
    - expect: On checkout information page
  3. Leave all fields empty, click 'Continue'
    - expect: Error 'First Name is required' appears
  4. Verify page stays, error message visible
    - expect: Error persists, cannot proceed
  5. Fill First Name 'John', leave others empty, click 'Continue'
    - expect: Error 'Last Name is required' appears
  6. Verify error for Last Name
    - expect: Error persists
  7. Fill Last Name 'Doe', leave zip empty, click 'Continue'
    - expect: Error 'Zip/Postal Code is required' appears
  8. Verify error for Zip/Postal Code
    - expect: Error persists

#### 1.3. Negative: Invalid Data Validation

**File:** `tests/checkout/negative-invalid-data-validation.spec.ts`

**Steps:**
  1. Navigate to checkout information with items in cart
    - expect: On checkout information page
  2. Enter First Name: 'J@hn', Last Name: 'D03', Zip: '12!45'
    - expect: Fields accept special characters
  3. Click 'Continue' and verify if it accepts or shows error
    - expect: Proceeds to overview (assuming no validation)
  4. Enter very long names and zip codes
    - expect: Fields accept long strings
  5. Click 'Continue' and check behavior
    - expect: Proceeds or shows appropriate errors

#### 1.4. Edge Case: Attempt Checkout with Empty Cart

**File:** `tests/checkout/edge-case-empty-cart-checkout.spec.ts`

**Steps:**
  1. Login without adding items
    - expect: User logged in, cart empty
  2. Verify cart is empty
    - expect: Cart badge shows 0 or not visible
  3. Attempt to navigate to cart and click checkout if possible
    - expect: Cannot access checkout or button disabled
  4. Verify behavior when trying to checkout empty cart
    - expect: Error or redirect if attempted

#### 1.5. Navigation: Cancel at Each Step

**File:** `tests/checkout/navigation-cancel-at-each-step.spec.ts`

**Steps:**
  1. Have items in cart, on cart page
    - expect: On cart page
  2. Click 'Cancel' on checkout information page
    - expect: Redirected back to cart
  3. From overview, click 'Cancel'
    - expect: Redirected back to cart
  4. Verify items still in cart after cancels
    - expect: Cart contents preserved

#### 1.6. Navigation: Continue Shopping from Cart

**File:** `tests/checkout/navigation-continue-shopping.spec.ts`

**Steps:**
  1. Have items in cart
    - expect: On cart page
  2. Click 'Continue Shopping'
    - expect: Redirected to products page
  3. Verify back on products page
    - expect: Products page displayed
  4. Go back to cart, verify items still there
    - expect: Cart contents preserved

#### 1.7. UI Element Validation

**File:** `tests/checkout/ui-element-validation.spec.ts`

**Steps:**
  1. Verify on products page: header, products grid, prices, buttons
    - expect: All UI elements present and correct
  2. Verify header elements
    - expect: Cart icon, badge, menu button present
  3. Verify cart page elements
    - expect: On cart: items list, buttons
  4. Verify checkout info page elements
    - expect: On checkout info: form fields, buttons
  5. Verify overview page elements
    - expect: On overview: summary, payment, shipping, totals, buttons
  6. Verify completion page elements
    - expect: On complete: message, button
  7. Test on different screen sizes if possible
    - expect: Responsive design on mobile

#### 1.8. Boundary: Quantity and Price Calculations

**File:** `tests/checkout/boundary-quantity-limits.spec.ts`

**Steps:**
  1. Add multiple quantities of same item if possible, check totals
    - expect: Correct totals for multiple quantities
  2. Verify tax is 8% of subtotal (3.20 on 39.98)
    - expect: Tax calculation correct
  3. Verify total calculation
    - expect: Total = subtotal + tax

#### 1.9. Access Control: Not Logged In

**File:** `tests/checkout/access-control-not-logged-in.spec.ts`

**Steps:**
  1. Try to navigate to /cart.html without login
    - expect: Cannot access cart or checkout without login
  2. Verify redirect to login page
    - expect: Redirected to login

#### 1.10. Back Button Behavior

**File:** `tests/checkout/back-button-behavior.spec.ts`

**Steps:**
  1. Use browser back button at each step
    - expect: Browser back works correctly
  2. Verify navigation with back button
    - expect: State preserved or appropriate behavior
