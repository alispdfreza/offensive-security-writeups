# Client-Side Price Manipulation in Shopping Cart

## Vulnerability Summary

| Field | Details |
|---|---|
| **Vulnerability** | Client-Side Price Manipulation |
| **Category** | Business Logic Vulnerability |
| **Affected Component** | Shopping Cart / Customer API |
| **Affected Endpoint** | `POST /api/customers` |
| **Severity** | High – Potential Business Impact |
| **Status** | Fixed |
| **Testing Method** | Manual Security Testing |
| **Disclosure** | Authorized for Public Disclosure |

## 1. Overview

A business logic vulnerability was identified in the shopping cart submission process.

During testing, the application was found to accept product price information directly from the client-side request without properly validating it against the price stored on the server.

By intercepting the request and changing the `price` parameter to `1`, it was possible to submit cart data containing the modified price.

This indicates that the backend did not adequately verify the integrity of client-submitted pricing information.

The issue was reported to the responsible organization and has since been fixed.

## 2. Affected Functionality

The affected functionality was the shopping cart submission process.

The application used the following endpoint:

```http
POST /api/customers
```

The request included a `cart` array containing product details such as:

- Product ID and name
- Product price and previous price
- Brand and category
- Selected product options
- Quantity

The application allowed the client to provide the product price as part of this request. This value could be modified before the request reached the server.

## 3. Steps to Reproduce

1. Open the shopping platform.
2. Add a product to the shopping cart.
3. Intercept the cart submission request using Burp Suite.
4. Locate the `price` field inside the `cart` array.
5. Change the price to `1`.
6. Forward the modified request.
7. Observe that the application accepts the cart data containing the modified price.

## 4. Proof of Concept (PoC)

The following is a sanitized example of the intercepted request.

**Modified HTTP request:**

```http
POST /api/customers HTTP/1.1
Host: <REDACTED>
Origin: <REDACTED>
Cookie: <REDACTED>
Content-Type: application/json

{
  "phone": "<REDACTED>",
  "cart": [
    {
      "id": "15",
      "name": "<REDACTED>",
      "price": 1,
      "oldPrice": 37800000,
      "brand": "<REDACTED>",
      "image": "<REDACTED>",
      "category": "<REDACTED>",
      "selectedColor": "<REDACTED>",
      "quantity": 1
    }
  ]
}
```

**Manipulated parameter:**

```json
{
  "price": 1
}
```

The product's submitted price was changed to `1` before the request was forwarded.

## 5. Expected vs. Observed Behavior

**Expected Behavior**

The backend should retrieve the product's actual price using its product ID. It should then calculate the order total using trusted server-side data, ignoring any price supplied by the client.

**Observed Behavior**

The application accepted cart data containing the modified client-submitted price.

This suggests that the backend did not properly validate the submitted price against the authoritative product price.

*Note: The testing confirmed acceptance of the modified cart data. It did not independently establish whether the manipulated price was used in the final payment transaction.*

## 6. Security Impact

If the manipulated price is used during order processing, this vulnerability could allow an attacker to:

- Submit products at prices lower than their intended prices.
- Manipulate order totals.
- Cause financial losses to the business.
- Abuse the purchasing process through automated requests.

The actual impact depends on whether the backend uses the submitted price when calculating the final order amount and processing payment.

## 7. Root Cause

The root cause was insufficient server-side validation of client-controlled pricing information.

The backend appeared to rely on the `price` value provided in the request instead of retrieving the correct price from a trusted server-side source.

All client-submitted data should be treated as untrusted, especially when it affects financial transactions.

## 8. Recommended Remediation

The following measures are recommended:

1. **Validate Prices on the Server:** Retrieve product prices from the database using the submitted product ID.
2. **Ignore Client-Submitted Prices:** Do not use client-provided `price` or `oldPrice` values when calculating order totals.
3. **Calculate Order Totals on the Backend:** Calculate subtotals, discounts, taxes, and final totals server-side.
4. **Validate Cart Data:** Verify product IDs, quantities, availability, and selected options.
5. **Protect Payment Integrity:** Ensure payment amounts are calculated and verified by the backend.
6. **Add Security Tests:** Test that modifying client-side prices cannot affect the final order amount.

## 9. Remediation Status

**Status: Fixed**

The vulnerability was responsibly disclosed to the affected organization.

The organization acknowledged the reported issue and implemented a fix to address the client-side price manipulation.

## 10. Conclusion

A business logic vulnerability was discovered in the shopping cart functionality. It allowed a client to modify the product price included in a cart submission request.

The finding highlighted the importance of validating all financial data on the server rather than trusting values supplied by the client.

The vulnerability was responsibly reported to the organization and has since been fixed.