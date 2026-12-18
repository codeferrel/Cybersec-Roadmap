
Lab: Reflected XSS into HTML context with most tags and attributes blocked

This lab contains a reflected XSS vulnerability in the search functionality but uses a web application firewall (WAF) to protect against common XSS vectors.
To solve the lab, perform a cross-site scripting attack that bypasses the WAF and calls the print() function. 
![xss 13](image/xss13b.png)
To solve this lab, you first probe the search parameter and discover that while standard HTML tags and event handlers are blocked by a Web Application Firewall (WAF), the <body> tag and the onresize event attribute remain permitted. Because the onresize event requires a change in the viewport's dimensions to execute, you craft an exploit using an <iframe> that loads the vulnerable search URL containing the payload "><body onresize=print()>. Finally, you attach an onload attribute to the <iframe> itself (onload=this.style.width='100px') so that as soon as the frame finishes loading, it automatically resizes its width, triggering the onresize event inside the injected body tag and executing the print() function without requiring manual interaction from the victim.
And Finally we solved the lab
![xss 13](image/xss13a.png)

