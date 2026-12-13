Lab: Reflected XSS into a JavaScript string with angle brackets HTML encoded

This lab contains a reflected cross-site scripting vulnerability in the search query tracking functionality where angle brackets are encoded. The reflection occurs inside a JavaScript string. To solve this lab, perform a cross-site scripting attack that breaks out of the JavaScript string and calls the alert function. 

![Before Solve](image/xss8b.png)
To solve this lab, enter the payload '-alert(1)-' into the search bar (or directly into the URL parameter as ?search='-alert(1)-') and submit it. Because your input is reflected directly inside a single-quoted JavaScript string within a <script> block without proper escaping, the first single quote closes the string early, the minus operators force the browser's JavaScript engine to execute alert(1), and the final single quote cleanly re-opens the remaining string so the code runs without syntax errors and triggers the alert popup.

And Boom we solved the lab
![After solve](image/xss8a.png)