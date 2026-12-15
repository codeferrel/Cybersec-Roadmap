Lab: DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded
![xss 10](image/xss10b.png)
To solve this lab, inject the payload {{$on.constructor('alert(1)')()}} into the search box, which bypasses the application's HTML-encoding of angle brackets (< >) and double quotes (") because AngularJS evaluates expressions enclosed in double curly braces ({{ }}) directly within the ng-app scope. Since AngularJS blocks direct access to global objects like window or alert inside its sandbox, this payload exploits the built-in $on scope method to access its .constructor property—which resolves to the global JavaScript Function constructor—allowing it to dynamically instantiate and immediately invoke a new function containing alert(1) using only single quotes and parentheses that pass through the server's filter unmodified.
![xss](image/xss10a.png)
The Lab is solved
![xss](image/xss10c.png)