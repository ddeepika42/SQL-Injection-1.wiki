
# Lab: [CORS](https://portswigger.net/web-security/cors) vulnerability with basic origin reflection
## This website has an insecure CORS configuration in that it trusts all origins.

To solve the lab, craft some JavaScript that uses CORS to retrieve the administrator's API key and upload the code to your exploit server. The lab is solved when you successfully submit the administrator's API key.

You can log in to your own account using the following credentials: wiener:peter

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/fc3885a1-a078-4666-bb87-05edc8ab8803)

``Review the history and observe that your key is retrieved via an AJAX request to /accountDetails, and the response contains the Access-Control-Allow-Credentials header suggesting that it may support CORS.``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/d49da65a-3ba8-4aca-8d38-e12b44833d6f)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/c798f776-80d8-4879-8034-735643c9b848)
 
``add header``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/1661dc73-ddc1-4a35-a99d-e3037c5e2eef)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/f8dc14e4-1782-48d0-a9df-597f0f0b6072)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/8c817c1e-807a-4356-9cb8-d14e953e5946)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/0456b1eb-609b-415d-8f8e-55f842b4f06d)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/ab08381b-1db7-43e8-8672-7bc50ead3bb4)


# Lab: [CORS](https://portswigger.net/web-security/cors) vulnerability with trusted null origin
## This website has an insecure CORS configuration in that it trusts the "null" origin.

To solve the lab, craft some JavaScript that uses CORS to retrieve the administrator's API key and upload the code to your exploit server. The lab is solved when you successfully submit the administrator's API key.

You can log in to your own account using the following credentials: wiener:peter

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/42ce5840-e8d0-4768-ae5e-1a18b72795b2)


# Lab: [CORS](https://portswigger.net/web-security/cors) vulnerability with trusted insecure protocols
## This website has an insecure CORS configuration in that it trusts all subdomains regardless of the protocol.

To solve the lab, craft some JavaScript that uses CORS to retrieve the administrator's API key and upload the code to your exploit server. The lab is solved when you successfully submit the administrator's API key.

You can log in to your own account using the following credentials: wiener:peter

## Total completed labs in CORS:
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/22f9e54d-4fdd-4974-ba9e-180fa08ca472)



