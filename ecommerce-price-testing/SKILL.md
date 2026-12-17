---
name: ecommerce-price-testing
description: Test product price consistency across Product Details Page (PDP), Cart, and Checkout.
---

# E-commerce Price Testing Skill

## Objective

Verify that product prices remain consistent across PDP, Cart, and Checkout.

## Testing Instructions

### 1. Product Details Page (PDP)

- Verify product name and SKU.
- Record the selected variant or shade.
- Record the displayed price and currency.
- Check whether a discount is applied.

### 2. Cart

- Verify the product name and SKU.
- Compare the unit price with the PDP price.
- Verify quantity and subtotal.
- Check discounts or promotional adjustments.

### 3. Checkout

- Verify product price and quantity.
- Compare the subtotal with the Cart.
- Check shipping, taxes, and discounts separately.
- Verify the final total calculation.

## Expected Results

- Product prices should remain consistent across the three stages.
- The currency must match the selected market.
- Any unexpected price difference must be documented.

## Test Report

Record:

- Test Case ID
- Product Name
- SKU
- Page
- Expected Price
- Actual Price
- Status (PASS / FAIL)
- Notes

## Important Rules

- Never invent prices or SKUs.
- If information is unavailable, record "Not displayed".
- Never complete a real payment or place an order.
- Report discrepancies clearly.
