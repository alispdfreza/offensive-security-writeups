# Lab Objective

**Lab:** [Expired Coupon](https://help.owasp-juice.shop/part2/improper-input-validation.html#successfully-redeem-an-expired-campaign-coupon-code)  
**Difficulty:** 4 star  
**Objective:** Successfully redeem an expired promotional campaign coupon by exploiting client-controlled date validation.  
**Tools:** Burp Suite, Browser Developer Tools

## 1. Access OWASP Juice Shop

Open the OWASP Juice Shop application in your browser.

Navigate to the shopping basket and locate the coupon redemption functionality, which allows promotional codes to be applied to purchases.

![1](./images/01-coupon-redemption.png)

## 2. Discover Historical Campaign Coupons

Open the browser's Developer Tools and search across the application's source files for:

```text
campaign
```
The search results point to `main.js`, where the campaign configuration is defined. Inspect the matching section and identify the historical promotional code:

```javascript
WMNSDY2019: {
    validOn: 15519996e5,
    discount: 75
}
```

This reveals that expired promotional campaigns remain in the frontend code.

![2](./images/02-coupon-discovery.png)

## 3. Analyze the Campaign Validation Logic

Inspect the coupon validation logic in the frontend code.

The campaign configuration contains a validOn timestamp representing the campaign's validity date. Convert it using JavaScript:

```javascript
new Date(15519996e5)
```

The result confirms the campaign was valid only on **March 8, 2019**.

Because the application relies on the client-side date `new Date()` when validating the coupon against `validOn`, the expiration check can be bypassed by overriding the browser's Date object.

![3](./images/03-campaign-analysis.png)

## 4. Override Browser Date

Open the browser Developer Tools console.

Override the Date constructor so that `new Date()` returns the campaign's `validOn` timestamp:

```javascript
// Override Date to always return the validOn timestamp (with timezone adjustment)
const originalDate = Date;
Date = class extends originalDate {
  constructor(...args) {
    if (args.length === 0) super(15519996e5); // March 8, 2019
    else super(...args);
  }
};
```

![4](./images/04-override-browser-date.png)

## 5. Redeem the Coupon

Apply the expired coupon code in the basket:

```text
WMNSDY2019
```

The date check now matches the campaign's validity date, the validation check is bypassed, and the 75% discount is applied. You can now finish your purchase.

![5](./images/05-coupon-validation.png)

---

**Challenge Completed Successfully.**

The Expired Coupon challenge was completed by overriding the browser's Date object to simulate the campaign's original validity date. Because coupon expiration was validated using client-controlled date information, the expired `WMNSDY2019` coupon was accepted and the discount was applied.