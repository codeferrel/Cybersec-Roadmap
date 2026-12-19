Lab: Stored DOM XSS

This lab demonstrates a stored DOM vulnerability in the blog comment functionality. To solve this lab, exploit this vulnerability to call the alert() function. 
![xss](image/xss12b.png) 

In this lab, the comment section uses a flawed client-side escapeHTML function that attempts to sanitize user input via html.replace('<', '&lt;').replace('>', '&gt;') before inserting it into the page with innerHTML, but because string arguments in JavaScript's .replace() method only replace the first matching character rather than all occurrences (there is no global g regex flag), the sanitizer is effectively "one bracket deep," which is why the payload <><img src=1 onerror=alert(1)> works: the leading sacrificial <> pair absorbs the sanitizer's single < and > replacements — turning them into harmless &lt; and &gt; — leaving the actual <img src=1 onerror=alert(1)> tag completely intact so the browser's HTML parser executes the onerror handler when innerHTML renders the comment, whereas a standard payload like <img src=1 onerror=alert(1)> fails because the sanitizer consumes the < and > of the <img> tag itself and breaks it before it can be parsed.
![xss 12](image/xss12a.png) 