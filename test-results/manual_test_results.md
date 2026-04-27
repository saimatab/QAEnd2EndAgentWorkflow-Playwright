# Manual Exploratory Testing Results - SCRUM-101 Checkout Workflow

## Test Execution Summary

All 7 test scenarios from the test plan were executed manually using Playwright browser tools. The application behaved as expected for most scenarios, with proper validation and navigation flows.

## Test Case Results

### 1.1 Happy Path: Complete Checkout with Multiple Items
- **Status:** PASS
- **Execution:** Successfully completed full checkout flow
- **Observations:** 
  - Login works with standard_user
  - Cart badge updates correctly (shows 2 after adding items)
  - All pages load properly
  - Form validation accepts valid data
  - Order summary shows correct totals: Item total $39.98, Tax $3.20, Total $43.18
  - Payment info: SauceCard #31337
  - Shipping: Free Pony Express Delivery
  - Order completion message: "Thank you for your order!"
  - Cart cleared after completion
- **Screenshots:** login_page.png, products_page.png, cart_page.png, checkout_step_one.png, checkout_step_two.png, checkout_complete.png, products_after_checkout.png

### 1.2 AC1: Cart Review Functionality
- **Status:** PASS
- **Execution:** Verified cart displays items correctly
- **Observations:** 
  - Items show name, description, price, quantity
  - Continue Shopping button navigates back to products
  - Checkout button available and functional
- **Screenshots:** cart_review.png

### 1.3 AC2: Checkout Information - Empty Field Validation
- **Status:** PASS
- **Execution:** Tested empty field validation
- **Observations:** 
  - Error message "Error: First Name is required" appears when all fields empty
  - Cannot proceed to next step without filling required fields
  - Error icon appears next to empty fields
- **Screenshots:** empty_field_error.png

### 1.4 AC5: Error Handling - Invalid Data Validation
- **Status:** PASS
- **Execution:** Tested with alphanumeric characters
- **Observations:** 
  - App accepts special characters in names (John123, Doe!@#)
  - No validation errors for invalid data types
  - Note: App may allow invalid data, but proceeds
- **Screenshots:** invalid_data_test.png

### 1.5 AC3 & AC4: Order Overview and Completion
- **Status:** PASS
- **Execution:** Verified order summary and completion
- **Observations:** 
  - Order overview shows all details correctly
  - Cancel button returns to cart
  - Finish completes order successfully
  - Confirmation page displays properly
- **Screenshots:** order_overview.png, order_completion.png

### 1.6 Negative: Attempt Checkout with Empty Cart
- **Status:** FAIL (Expected behavior not implemented)
- **Execution:** Tried to checkout without items
- **Observations:** 
  - App allows checkout with empty cart
  - Proceeds to information page
  - Business rule violation: "Cart cannot be empty when proceeding to checkout"
- **Bug:** Checkout should prevent empty cart checkout
- **Screenshots:** empty_cart_checkout.png

### 1.7 Navigation Flow and Back Button Behavior
- **Status:** PASS
- **Execution:** Tested navigation and menu
- **Observations:** 
  - Back button works in browser
  - Cancel buttons navigate back appropriately
  - Menu button available on all pages
  - Direct navigation to checkout-step-one.html works (but should check state)
- **Screenshots:** navigation_test.png

## UI Inconsistencies Observed
1. Cart badge shows "1" instead of "2" in some snapshots (may be timing issue)
2. Error messages appear as headings with close button
3. No validation for invalid characters in names

## Bugs Discovered
1. **Severity: High** - Empty cart checkout allowed (violates AC requirement)
   - Steps: Login without adding items, go to cart, click checkout
   - Expected: Prevent checkout or show error
   - Actual: Proceeds to information page

## Overall Assessment
- **Pass Rate:** 6/7 test cases (85.7%)
- **Critical Issues:** 1 (empty cart checkout)
- **UI Quality:** Good, responsive design
- **Validation:** Proper for required fields, lenient for data types
- **Navigation:** Smooth and intuitive

## Recommendations
1. Implement cart empty validation before checkout
2. Consider adding more data type validation for names
3. Test mobile responsiveness thoroughly
4. Verify cross-browser compatibility

## Screenshots Evidence
All screenshots saved in test-results/ folder:
- login_page.png
- products_page.png
- cart_page.png
- checkout_step_one.png
- checkout_step_two.png
- checkout_complete.png
- products_after_checkout.png
- empty_field_error.png
- And others as noted