# 1.Level Low 
Untrusted Input: The payload 192.168.1.17 |dir is submitted through the ip parameter ($_REQUEST['ip']).
No Sanitization: The input is concatenated directly into shell_exec() with no validation or escaping:
php

shell_exec( 'ping  ' . $target );
![Low 1](assets/ci1.png)
Execution: Even though ping output is piped, dir ignores standard input and executes immediately on the OS.

Output Reflection: The result of dir is stored in $cmd and echoed inside <pre>{$cmd}</pre>, disclosing the directory contents of D:\xampp\htdocs\DVWA\vulnerabilities\exec.