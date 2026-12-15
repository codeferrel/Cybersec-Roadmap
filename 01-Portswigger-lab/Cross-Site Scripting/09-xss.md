Lab: DOM XSS in document.write sink using source location.search inside a select element

This lab contains a DOM-based cross-site scripting vulnerability in the stock checker functionality. It uses the JavaScript document.write function, which writes data out to the page. The document.write function is called with data from location.search which you can control using the website URL. The data is enclosed within a select element.

To solve this lab, perform a cross-site scripting attack that breaks out of the select element and calls the alert function. 

![Before solve](image/xss9b.png)
To solve this lab Change the URL to include a suitable XSS payload inside the storeId  parameter as follows:
product?productId=1&storeId="></select><img%20src=1%20onerror=alert(1)
![Proses to solve](image/xss9p.png)
And Boom we solved the lab
![solved](image/xss9a.png)
