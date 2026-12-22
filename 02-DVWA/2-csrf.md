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