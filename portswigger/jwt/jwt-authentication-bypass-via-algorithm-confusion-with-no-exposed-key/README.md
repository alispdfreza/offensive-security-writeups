# Lab Objective

**Lab:** [JWT authentication bypass via algorithm confusion with no exposed key](https://portswigger.net/web-security/jwt/algorithm-confusion/lab-jwt-authentication-bypass-via-algorithm-confusion-with-no-exposed-key)  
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

## 3. Obtain Two JWT Tokens

Log out of the application and log in again to generate a second JWT.

- Capture both JWTs from the `session` cookie.
- Save both tokens for the public key derivation process.

![3](./images/03-second-token.png)

## 4. Derive the Public Key

Use PortSwigger's `sig2n` tool through Docker to attempt to recover the public key:

```bash
docker run --rm -it portswigger/sig2n <JWT1> <JWT2>
```

The tool analyzes both JWTs and attempts to derive candidate public keys. Its output includes:

- Candidate RSA modulus (`n`) values.
- Base64-encoded X.509 public keys.
- Tampered JWTs signed using the candidate keys.

![4](./images/04-run-sig2n.png)

## 5. Identify the Valid Candidate

Test each generated tampered JWT to identify the correct public key:

- Replace the `session` cookie with a candidate JWT.
- Send a request to `/my-account`.
- Examine the server's response.

Interpret the results as follows:

- `200 OK`: The JWT was accepted. The candidate key is valid.
- `302 Redirect to /login`: The JWT was rejected. Test the next candidate.

![5](./images/05-find-valid-jwt.png)

## 6. Create a Symmetric Key

Once the valid candidate has been identified, copy its Base64-encoded X.509 public key.

In **JWT Editor → Keys**:

- Select **New Symmetric Key**.
- Replace the `k` parameter with the Base64-encoded public key.
- Save the key.

![6](./images/06-symmetric-key.png)

## 7. Modify and Sign the JWT

Open **Burp Repeater → JSON Web Token**:

- Change the `alg` header value to `HS256`.
- Update the `sub` claim to `administrator`.
- Select **Sign**.
- Choose the newly created symmetric key.
- Select **Don't modify header**.

![7](./images/07-sign-token.png)

## 8. Verify Administrator Access

Send the modified request using **Repeater**.

**Result:** The server accepts the modified JWT, granting administrator privileges and allowing access to the `/admin` interface.

![8](./images/08-locate-user.png)

## 9. Delete the Target User

Update the request path to:

```text
/admin/delete?username=carlos
```

Send the request to execute the deletion.

![9](./images/09-user-deleted.png)

---

**Lab Completed Successfully.**

The JWT algorithm confusion vulnerability was exploited by deriving the server's public key from multiple JWTs and using it as a symmetric signing secret. This allowed administrator access and the deletion of the target user `carlos`.