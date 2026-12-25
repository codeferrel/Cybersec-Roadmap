Lab: Reflected XSS into a JavaScript string with single quote and backslash escaped

This lab contains a reflected cross-site scripting vulnerability in the search query tracking functionality. The reflection occurs inside a JavaScript string with single quotes and backslashes escaped.
To solve this lab, perform a cross-site scripting attack that breaks out of the JavaScript string and calls the alert function. 
![before solve](image/xss16b.png)
This lab is potentially vulnerable to Reflected XSS because the searchTerms parameter is reflected inside an inline <script> block (JavaScript string context) where single quotes and backslashes are escaped, but HTML angle brackets (<, >) are left unescaped. By injecting a closing </script> tag followed by a new script or HTML payload (e.g., </script><script>alert(1)</script>), an attacker can completely terminate the existing <script> container—bypassing the quote escaping entirely—and force the browser to execute arbitrary JavaScript in the victim's context.
![proses to solve](image/xss16p.png)
The payload executed successfully and solved the lab.
![Lab xss 16 solved](image/xss16a.png)