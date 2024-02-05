## 1. Lab: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data
This lab contains a SQL injection vulnerability in the product category filter. When the user selects a category, the application carries out a SQL query like the following:
**SELECT * FROM products WHERE category = 'Gifts' AND released = 1**

To solve the lab, perform a SQL injection attack that causes the application to display one or more unreleased products.

-Modify the category parameter, giving it the value **'+OR+1=1--**
* 1=1 part is a condition that always evaluates to true.
* So, when combined with the comment indicator (--), it's an attempt to manipulate a query to always return true, which could be used to bypass authentication or retrieve unauthorized data.

-The response in the category=Accessories consists of products such as
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/454ac5db-f8fe-49aa-8ddb-2fa5ba8b2868)

-The response now contains one or more unreleased products. 
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/6537bc99-03c4-4ddd-861c-bb3d9715be49)

## 2. Lab: SQL injection vulnerability allowing login bypass
 This lab contains a SQL injection vulnerability in the login function.

To solve the lab, perform a SQL injection attack that logs in to the application as the **administrator** user. 

-Perform SQLi attack and login in as administrator user.
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/2b2df46b-a7cb-46fb-bc4d-09f3630f8cd6)

-Navigate to the login page, through My Account in the webpage
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/64136279-b17b-4900-8e8f-0dc15ea9324a)

-Perform a SQLi for the user **administrator**
-Give the username as administrator'--, password as any name(eg. admin)

-SQL injection, the attacker is trying to manipulate a query by injecting this string to comment out the rest of the original query.

-SELECT * FROM users WHERE username = 'administrator'-- AND password = 'some_password';

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/f26e1156-be4b-467b-b958-29eb10d21f8f)

## 3. Lab: SQL injection attack, querying the database type and version on Oracle
 This lab contains a SQL injection vulnerability in the product category filter. You can use a UNION attack to retrieve the results from an injected query.

To solve the lab, display the database version string. 

-Burp Suite acts as an intercepting proxy, allowing users to intercept and modify HTTP requests and responses between the browser and the web server.

-The query is returning two columns, both of which contain text, using a payload like the following in the category parameter = Accessories.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/507686ca-3dd7-4825-b74a-af4486fcd030)

-Display the payload database version
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/16f4ed60-9326-4e60-97f5-ac6414e71d44)


![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/14e6d33c-fa39-4b33-80dd-be60bc86facb)


## 4. Lab: SQL Injection attack, listing the database contents on non-Oracle databases
 This lab contains a SQL injection vulnerability in the product category filter. The results from the query are returned in the application's response so you can use a UNION attack to retrieve data from other tables.

The application has a login function, and the database contains a table that holds usernames and passwords. You need to determine the name of this table and the columns it contains, then retrieve the contents of the table to obtain the username and password of all users.

To solve the lab, log in as the administrator user. 

We first analyze which column the query is being returned and contains the users text data:
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/043511f4-ad7b-4468-9351-39a4c5b9d038)

Then, retrieve the list of tables in the database: 
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/a01fcf31-16b1-4eab-83b7-b377a3eb6430)

Obtain the name of the table containing user credentials:
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/318b5e18-5b11-4381-ac62-895b392ffdee)

**users_kytrpd**

We then found the user details from the above:
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/f84589ea-d6c8-449e-8d85-bbf7ad0a8f18)

**username_rlzidj** , **password_pkilyn**

We find the password for the administrator user and then use it to log in in the webpage.
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/36174f75-8e53-4dd5-8e1b-783838a68780)

**username: administrator** , **password:jlt59oxqndt503cmff1g**

Hence, administrator is the user login
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/629e1ebe-6a4c-4e7d-ab30-1ac5793d463d)


## 5. Lab: SQL Injection attack, listing the database contents on Oracle
This lab contains a SQL injection vulnerability in the product category filter. The results from the query are returned in the application's response so you can use a UNION attack to retrieve data from other tables.

The application has a login function, and the database contains a table that holds usernames and passwords. You need to determine the name of this table and the columns it contains, then retrieve the contents of the table to obtain the username and password of all users.

To solve the lab, log in as the administrator user. 

We first analyze which column the query is being returned and contains the users text data by using a payload in filter category:
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/34f75194-3efe-4ea2-a712-7d044907a2e4)

Then, retrieve the list of tables in the database and table containing the user details:
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/06e6168c-286c-4d68-9ca9-0a07333e61ee)

**USERS_DDLWBA**

Replacing the user detail and obtaining the column details in the table:
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/e18c4981-6d5c-433e-ba4a-b9d336706262)

**USERNAME_DVMMQL** , **PASSWORD_APCZND**

Replacing the details of the column names we get the administrator details:
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/c012b0dd-71a0-499e-b1cc-5b4d0ec90d82)

**username: administrator** , **password hwlbjursgonsdjk2dije**

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/2ad15e76-43bc-4813-b579-c27e4b7dea25)


## 6. Lab: SQL Injection attack, determining the number of columns returned by the query.
 This lab contains a SQL injection vulnerability in the product category filter. The results from the query are returned in the application's response, so you can use a UNION attack to retrieve data from other tables. The first step of such an attack is to determine the number of columns that are being returned by the query. You will then use this technique in subsequent labs to construct the full attack.

To solve the lab, determine the number of columns returned by the query by performing a SQL injection UNION attack that returns an additional row containing null values

We modify the request that sets the product category filter: 
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/2429e0b9-276c-4a64-a1e4-49ad933af860)

We modify the category parameter to add an additional column containing a null value: 
* NULL,NULL,NULL: In the context of SQL injection, these are placeholder values that are used to fill in the columns of the injected SELECT statement.
* NULL values should match the number of columns in the original SELECT statement.
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/357949e1-6dda-4382-9aa0-92178a74eb4e)

'+UNION+SELECT+NULL,NULL,NULL--
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/905bc504-15d1-441b-a0b4-6aba67048c5d)


## 7. Lab: SQL Injection attack, finding a column containing text
This lab contains a SQL injection vulnerability in the product category filter. The results from the query are returned in the application's response, so you can use a UNION attack to retrieve data from other tables. To construct such an attack, you first need to determine the number of columns returned by the query. You can do this using a technique you learned in a [previous lab]. The next step is to identify a column that is compatible with string data.

The lab will provide a random value that you need to make appear within the query results. To solve the lab, perform a SQL injection UNION attack that returns an additional row containing the value provided. This technique helps you determine which columns are compatible with string data.

Make the database retrieve the string: '3Qnqp7'

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/4a36a237-05dd-48e3-8aad-ea0402fd6f02)

'+UNION+SELECT+NULL,'3Qnqp7',NULL--
* NULL,'3Qnqp7',NULL: In this case, the injected SELECT statement has three columns.
* The second column is populated with the value '3Qnqp7'.
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/c2272e6a-4f28-4a06-8db0-8df684c6983c)


## 8. Lab: SQL Injection attack, retrieving data from other tables
 This lab contains a SQL injection vulnerability in the product category filter. The results from the query are returned in the application's response, so you can use a UNION attack to retrieve data from other tables. To construct such an attack, you need to combine some of the techniques you learned in previous labs.

The database contains a different table called users, with columns called username and password.

To solve the lab, perform a SQL injection UNION attack that retrieves all usernames and passwords, and use the information to log in as the administrator user. 

Obtain the number of columns and text data in the webpage:
'+UNION+SELECT+'abc','def'--
* The injected SELECT statement has two columns. 
* The values 'abc' and 'def' are used as the values in the first and second columns
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/48efe688-d9f3-41bb-84ad-c22dfa525bec)

The goal is to extract the values from the username and password columns of the users table.
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/d878ea23-9ca5-4010-b7ac-7be90b3a5860)

**administrator | mf4cocm14puz2aibwlhv**
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/5be0df18-7885-4e1f-9a1e-d20af8c39c6b)

## 9. Lab: SQL Injection attack, retrieving multiple values in a single column
 This lab contains a SQL injection vulnerability in the product category filter. The results from the query are returned in the application's response so you can use a UNION attack to retrieve data from other tables.

The database contains a different table called users, with columns called username and password.

To solve the lab, perform a SQL injection UNION attack that retrieves all usernames and passwords, and use the information to log in as the administrator user. 

* NULL,'abc': In this case, the injected SELECT statement has two columns. 
* The first column is filled with the NULL value, and the second column is populated with the value 'abc'.
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/317524c2-7b68-4b09-a8af-852f9ecd3ae8)

In order to retrieve the contents of the users table: 
* NULL,username||'*'||password: In this case, the injected SELECT statement has two columns. 
* The first column is filled with the NULL value, and the second column is a concatenation of the username, '*', and password columns.
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/f8e2135a-cb61-447e-bfd6-005cd03924c2)

The application's response contains usernames and passwords. 
**administrator*n4purv7w2pi7d6gq5qz0**
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/6d5e1470-5bb3-41bc-a343-b9959142d613


## 10. Lab: Blind SQL Injection conditional response
 This lab contains a blind SQL injection vulnerability. The application uses a tracking cookie for analytics, and performs a SQL query containing the value of the submitted cookie.

The results of the SQL query are not returned, and the application does not respond any differently based on whether the query returns any rows. If the SQL query causes an error, then the application returns a custom error message.

The database contains a different table called users, with columns called username and password. You need to exploit the blind SQL injection vulnerability to find out the password of the administrator user.

To solve the lab, log in as the administrator user. 
-Through the front page of the shop, we change/modify the request containing the TrackingId
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/25674055-fcd8-4014-b4ec-d0e772f13e87)

-We can see "Welcome back" message does not appear in the response.
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/63adf438-b419-41fc-a09a-795cbc59c6e6)

-We then try to  identify the user in the table, if the welcome back message exists then the user exits.
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/b7e4197d-0e3c-43d5-924c-cff72e9fc243)

-Confirm that username administrator exists users table
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/92a0147c-79b3-4f94-b920-27d132635f0d)

-Enumerate the password of the adminstrator user
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/77456a7f-3e9e-4b2c-adf9-cccfaca93a9a)

-Check until the length is short then When the condition stops being true the "Welcome back" message disappears, the length of the password is determined, which is in fact 20 characters long. 
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/17f785fc-8d4d-4bc8-8cce-e4b7b18e92dc)



## 11. Lab 
-We use Burp Suite to intercept and modify the request containing the TrackingId cookie
-This indicates that the target is probably using an Oracle database.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/05ee1175-ad7c-4a17-bb12-6e090dfe4b11)










