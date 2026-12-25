# Lab Objective

**Lab:** [Two Factor Authentication](https://help.owasp-juice.shop/part2/broken-authentication.html#solve-the-2fa-challenge-for-user-wurstbrot)  
**Difficulty:** 5 star  
**Objective:** Retrieve the TOTP secret belonging to `wurstbrot` through SQL injection, generate a valid authentication code, and successfully complete the user's two-factor authentication process.   
**Tools:** Burp Suite, Web Browser, [TOTP Authenticator](https://totp.danhersam.com)

## 1. Retrieve the Target User's TOTP Secret

The challenge does not expose the target's email or 2FA configuration directly on the login page. Using the technique from the prerequisite [Retrieve a list of all user credentials via SQL Injection](https://help.owasp-juice.shop/part2/injection.html#retrieve-a-list-of-all-user-credentials-via-sql-injection) challenge, we identified the target account `wurstbrot@juice-sh.op` and can now extract its TOTP secret.

Open OWASP Juice Shop, capture the product search request in Burp Suite, and send it to Repeater:

```http
GET /rest/products/search?q=
```

Modify the q parameter with the following SQL injection payload:

```sql
non-existent-product'))+UNION+SELECT+id,email,password,role,totpSecret,6,7,8,9,10+FROM+Users--
```

Inspect the JSON response for `wurstbrot`. The `totpSecret` is returned in the `deluxePrice` property and copy the recovered TOTP secret: 

```text
IFTXE3SPOEYVURT2MRYGI52TKJ4HC3KH
```

![1](./images/01-totp-secret.png)

## 2. Configure an Authenticator Application

Open [TOTP Authenticator](https://totp.danhersam.com) application and enter the recovered TOTP secret:

```text
IFTXE3SPOEYVURT2MRYGI52TKJ4HC3KH
```

The authenticator will now generate time-based, six-digit verification codes associated with the target user's account.

![2](./images/02-authenticator-setup.png)

## 3. Initiate Authentication as the Target User

Return to the OWASP Juice Shop login page and enter the following credentials:

```text
Email: wurstbrot@juice-sh.op'--
Password: anything
```

The modified email value uses SQL injection to bypass the password verification step.

Submit the login request.

![3](./images/03-login-request.png)

## 4. Complete the Two-Factor Authentication

Open [TOTP Authenticator](https://totp.danhersam.com) application and retrieve the currently generated six-digit verification code.

Enter the code into the OWASP Juice Shop 2FA verification form and submit it.

![4](./images/04-two-factor-prompt.png)

---

**Lab Completed Successfully.**

The TOTP secret belonging to `wurstbrot@juice-sh.op` was extracted through SQL injection. By importing the recovered secret into an authenticator application, a valid time-based verification code was generated and used to complete the account's two-factor authentication process.