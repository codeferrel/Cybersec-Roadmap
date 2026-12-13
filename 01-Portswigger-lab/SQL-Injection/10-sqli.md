Lab: SQL injection UNION attack, retrieving multiple values in a single column

 This lab contains a SQL injection vulnerability in the product category filter. The results from the query are returned in the application's response so you can use a UNION attack to retrieve data from other tables.
The database contains a different table called users, with columns called username and password.
To solve the lab, perform a SQL injection UNION attack that retrieves all usernames and passwords, and use the information to log in as the administrator user. 

steb 1 to solve this lab use union+select+null,null-- to select the number of column ,and we find 2 columns because whe we add null like 
union+select+null,null,null-- the Internal Server Error
![proses](image/sql10b.png)
Because we want to get username and password from users we use payload '+UNION+SELECT+NULL,username||'~'||password+FROM+users--
and we get the username and password to login as a administrator
![proses 2](image/sql10p.png)
And boom we solve the lab
![The lab is solved](image/sql10s.png)