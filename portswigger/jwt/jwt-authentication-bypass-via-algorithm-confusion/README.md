# Lab Objective

**Lab:** [JWT authentication bypass via algorithm confusion](https://portswigger.net/web-security/jwt/algorithm-confusion/lab-jwt-authentication-bypass-via-algorithm-confusion)  
**Difficulty:** Expert  
**Objective:** Exploit a JWT algorithm confusion vulnerability to obtain administrator access and delete the user `carlos`.  
**Tool:** [JWT Editor](https://portswigger.net/bappstore/26aaa5ded2f74beea19e2ed8345a93dd)

## 1. Access the Lab and Log In

Open the lab environment and log in using the following credentials:

```text
Username: wiener
Password: peter
```

![1](./images/01-my-account.png)

## 2. Attempt to Access the Admin Panel

Navigate to `/admin` and observe the server's response:

```text
Admin interface only available if logged in as an administrator.
```

This indicates that administrator privileges are required to access the admin panel.

![2](./images/02-admin.png)

## 3. Capture the Admin Request

Capture the request to `/admin` using Burp Suite and send it to **Repeater** for further analysis.

![3](./images/03-capture-admin.png)

## 4. Retrieve the Server's Public Key

Open the following JWK endpoint in your browser:

```text
https://<your-lab-id>.web-security-academy.net/jwks.json
```

Copy the public key object from the JSON response, excluding the outer array.

Example:

```json
{"kty":"RSA","e":"AQAB","use":"sig","kid":"892d1f79-c189-41ee-b969-7cb37546ffee","alg":"RS256","n":"qygy..."}
```

![4](./images/04-jwks-json.png)

## 5. Generate a Signing Key

In **JWT Editor → Keys**:

- Select **New RSA Key**.
- Paste the copied JWK.
- Save the key.
- Right-click the key and select **Copy Public Key as PEM**.

![5](./images/05-rsa-key.png)

## 6. Encode the Public Key

Open the **Decoder** tab in Burp Suite:

- Paste the copied PEM.
- Select Base64 encoding.
- Copy the encoded result.

![6](./images/06-encode-rsa-key.png)

## 7. Create a Symmetric Key

Return to **JWT Editor → Keys**:

- Select **New Symmetric Key**.
- Replace the `k` parameter with the Base64-encoded PEM.
- Save the key.

![7](./images/07-symmetric-key.png)

## 8. Modify the JWT

Return to **Repeater → JSON Web Token**:

- Change the `alg` header value to `HS256`.
- Update the `sub` claim to `administrator`.
- Select **Sign**.
- Choose the newly created symmetric key.
- Select **Don't modify header**.

![8](./images/08-sign-token.png)

## 9. Verify Administrator Access

Send the modified request using **Repeater**.

**Result:** The authentication bypass is successful, and the request is accepted with administrator privileges. The `/admin` interface is now accessible.

![9](./images/09-locate-user.png)

## 10. Delete the Target User

Update the request path to:

```text
/admin/delete?username=carlos
```

Send the request to execute the deletion.

![10](./images/10-user-deleted.png)

---

**Lab Completed Successfully.**

The JWT algorithm confusion vulnerability was exploited to bypass authentication, obtain administrator access, and delete the target user `carlos`.