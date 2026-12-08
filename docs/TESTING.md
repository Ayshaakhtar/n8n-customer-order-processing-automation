# Testing Guide

The workflow was tested using three scenarios.

## Test 1: Approved Order

**Input:**
```json
{
  "customer_name": "Rahim Ahmed",
  "email": "rahim@example.com",
  "product": "Wireless Mouse",
  "quantity": 3,
  "unit_price": 1500
}
```

**Expected result:**
- Total amount: 4500
- Order status: Approved
- Stock status: Available
- Order saved in Google Sheets
- Confirmation email sent

## Test 2: Rejected Order

**Input:**
```json
{
  "customer_name": "Karim Ahmed",
  "email": "karim@example.com",
  "product": "Wireless Mouse",
  "quantity": 15,
  "unit_price": 1500
}
```

**Expected result:**
- Total amount: 22500
- Order status: Rejected
- Stock status: Insufficient Stock
- Order saved in Google Sheets
- Rejection notification sent

## Test 3: Invalid Order

**Input:**
```json
{
  "customer_name": "Rahim Ahmed",
  "email": "rahim@example.com",
  "product": "Wireless Mouse",
  "quantity": 0,
  "unit_price": 1500
}
```

**Expected result:**
- Order rejected by validation
- HTTP status: 400
- Error response returned
- Invalid order is not processed as a valid order

## Test Summary

All three scenarios were tested successfully:
- Approved order
- Insufficient stock
- Invalid order data
