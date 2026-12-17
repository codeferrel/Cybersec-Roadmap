Lab: Reflected DOM XSS

This lab demonstrates a reflected DOM vulnerability. Reflected DOM vulnerabilities occur when the server-side application processes data from a request and echoes the data in the response. A script on the page then processes the reflected data in an unsafe way, ultimately writing it to a dangerous sink.
To solve this lab, create an injection that calls the alert() function

![xss 1](image/xss11p.png)

To solve the Reflected DOM XSS lab, start by searching a random string like test123, inspect the network response and searchResults.js, and see the result search term is reflected inside a JSON response and then processed by client-side JavaScript using the dangerous sink eval(), which executes the response as code rather than parsing it as data; the server attempts to sanitize double quotes by escaping them with a backslash, but it fails to escape backslashes themselves, so submitting the payload \"-alert(1)}// causes the server’s escape to be canceled by your own backslash, producing a double backslash that JavaScript treats as a literal backslash, which leaves the following quote unescaped, closes the JSON string early, injects -alert(1)} as executable JavaScript, and comments out the remaining JSON with //, resulting in alert(1) firing in the browser; the root cause is the combination of user-controlled input as the source, JSON reflection as transport, and eval() as the sink, and the proper fix is to replace eval() with JSON.parse() so the response is treated strictly as data

![xss 1](image/11xsssa.png)