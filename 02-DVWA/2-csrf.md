What is CSRF?
Cross-site request forgery (also known as CSRF) is a web security vulnerability that allows an attacker to induce users to perform actions that they do not intend to perform. It allows an attacker to partly circumvent the same origin policy, which is designed to prevent different websites from interfering with each other. 

## 1 Operator (low)
- **Protection:** None (no CSRF token, no `Referer` check, no current-password check)
- **Method:** `GET`
- **Payload tested:**
  text:
  http://192.168.1.43/DVWA/vulnerabilities/csrf/?password_new=admin&password_conf=admin&Change=Change
 ![csrf 1](assets/csrf1.png)
 Observation: The response shows Password Changed. and the password is updated without confirmation

 Verification

After the request, the new credentials were verified using the Test Credentials page. The server confirmed:
Valid password for 'admin'
![csrf](assets/csrf2.png)

In low.php, the input is taken directly from $_GET (password_new and password_conf). The code only checks if both values match, then hashes and updates the user's password in the database. There is no anti-CSRF token, no HTTP_REFERER check, and no current-password validation.

Because the request is a GET and relies only on the active session cookie, an attacker can embed this URL in an external page (e.g., an <img> tag). When the authenticated victim opens it, the browser automatically sends the session cookie and the password is changed silently.

## 2 Operator (medium)
- **Protection:** `HTTP_REFERER` check (must contain the server's hostname)
- **Method:** `GET`
- **Payload tested:**
  ```text
  http://192.168.1.43/DVWA/vulnerabilities/csrf/?password_new=medium&password_conf=medium&Change=Change
  1. Normal Browser Submission (Success)

Submitting the form directly from the browser succeeds because the browser automatically sends a Referer header pointing to the DVWA CSRF page
Result: Password Changed.
![csrf 3](assets/csrf3.png)

2. Direct / Cross-Origin Request (Blocked)

When the same URL is requested directly without a valid Referer header, the server rejects it:
text
That request didn't look correct.
A PHP notice also reveals the check: "HTTP_REFERER" in D:\xampp\htdocs\DVWA\vulnerabilities\csrf\source\medium.php on line 5
![csrf 4](assets/csrf4.png)
Reason (Blocked):
medium.php checks whether $_SERVER['HTTP_REFERER'] contains $_SERVER['SERVER_NAME']. Without a matching Referer, the request is denied.

3. Bypass via Burp Suite Repeater

The blocked request is intercepted in Burp Suite Repeater and the Referer header is manually added:

Referer: http://192.168.1.43/DVWA/vulnerabilities/csrf/
The server then accepts the request and responds with Password Changed.
![csrf 5](assets/csrf5.png)
Why the Bypass Works:
The Referer header is client-controlled and can be freely modified using a proxy or HTTP client. Since the server trusts this header as same-origin proof, spoofing it bypasses the protection

## 3 Operator (high)
![IMG CSRF 1](assets/csrfh1.png)
To solve the DVWA CSRF High-level challenge, the exploit chains a Cross-Site Scripting (XSS) vulnerability with an external JavaScript file (exploit1.js) to execute code within the victim's authenticated browser context, effectively bypassing the dynamic anti-CSRF token protection. The script first sends an asynchronous XMLHttpRequest (GET /dvwa/vulnerabilities/csrf/) to fetch the CSRF page HTML; once the response loads, the handleResponse callback uses the regular expression /user_token\' value\=\'(.*?)\' \/\>/ to parse and extract the victim's valid, session-bound user_token. It then immediately issues a second asynchronous XMLHttpRequest to the password change endpoint (index.php?password_new=hacker&password_conf=hacker&Change=Change&user_token=<token>), appending the freshly extracted token to the URL; because the request originates from the victim's own origin and includes the matching session token, the server accepts it as legitimate and changes the victim's password to hacker
![IMG CSRF 2](assets/csrfh2.png)
"Successful CSRF High-level bypass via DOM XSS executing exploit1.js, confirmed by 'Password Changed' response
![IMG CSRF 3](assets/csrfh3.pngpng)