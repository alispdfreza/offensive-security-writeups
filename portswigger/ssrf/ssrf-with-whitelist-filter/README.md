# Lab Objective

**Lab:** [SSRF with whitelist-based input filter](https://portswigger.net/web-security/ssrf/lab-ssrf-with-whitelist-filter)  
**Difficulty:** Expert  
**Objective:** Exploit a whitelist-based SSRF protection mechanism by abusing URL parsing inconsistencies to access the internal admin interface and delete the user `carlos`.  
**Tool:** Burp Suite (Repeater)

## 1. Access the Lab

Open the lab environment and navigate to any product page.

Locate the **Check stock** feature, which sends a request to an internal stock management system.

![1](./images/01-product-page.png)

## 2. Capture the Stock Check Request

Click **Check stock** and intercept the resulting HTTP request using Burp Suite.

Send the request to **Repeater** for further analysis.

Identify the `stockApi` parameter, which contains the URL used by the application to retrieve stock information.

![2](./images/02-stock-request.png)

## 3. Identify the Whitelist Protection

In **Repeater**, modify the `stockApi` parameter to:

```text
http://127.0.0.1/
```

Send the request and examine the server's response.

The application rejects the request because the hostname does not match the permitted value:

```text
stock.weliketoshop.net
```

This indicates that the application validates the hostname against a predefined whitelist before making the server-side request.

![3](./images/03-whitelist-validation.png)

## 4. Test URL Credential Parsing

Next, modify the `stockApi` parameter to:

```text
http://username@stock.weliketoshop.net/
```

Send the request.

**Observation:** The application accepts the URL because the hostname is still interpreted as `stock.weliketoshop.net`.

This confirms that the URL parser supports embedded credentials using the `@` character.

![4](./images/04-embedded-credentials.png)

## 5. Test URL Fragment Handling

Modify the URL by appending a `#` character to the username:

```text
http://username#@stock.weliketoshop.net/
```

Send the request.

The application rejects the modified URL.

**Observation:** The `#` character represents a URL fragment delimiter. Its presence changes how the URL is interpreted, causing the hostname validation to fail.

This behavior provides an opportunity to investigate inconsistencies between the application's validation logic and its HTTP request handling.

![5](./images/05-fragment-validation.png)

## 6. Bypass the Filter Using Double URL Encoding

To bypass the validation mechanism, double-URL encode the `#` character.

The encoded value is:

```text
%2523
```

For reference:

| Character | Encoding |
|---|---|
| `#` | `%23` |
| `%23` | `%2523` |

Replace the original URL with:

```text
http://username%2523@stock.weliketoshop.net/
```

Send the request.

**Observation:** The application returns an `Internal Server Error`.

This unusual response suggests that the validation layer and the backend HTTP client interpret the encoded URL differently.

The discrepancy indicates that the request may be reaching a different hostname than the one initially validated.

![6](./images/06-double-encoding.png)

## 7. Access the Internal Admin Interface

Use the URL parsing discrepancy to redirect the server-side request to the internal administrative interface.

Replace the `stockApi` parameter with:

```text
http://localhost:80%2523@stock.weliketoshop.net/admin
```

Send the request.

The URL exploits the difference in how the whitelist validation and backend HTTP client process the double-encoded fragment delimiter.

As a result, the backend request is directed to the internal admin interface at:

```text
http://localhost/admin
```

![7](./images/07-admin-access.png)

## 8. Delete the Target User

To complete the lab objective, modify the `stockApi` parameter to:

```text
http://localhost:80%2523@stock.weliketoshop.net/admin/delete?username=carlos
```

Send the request using **Repeater**.

This causes the server to access the internal administrative endpoint and execute the user deletion.

![8](./images/08-user-deleted.png)

---

**Lab Completed Successfully.**

The whitelist-based SSRF protection was bypassed by exploiting URL parsing inconsistencies and double URL encoding. This allowed access to the internal admin interface and the deletion of the target user `carlos`.