# Lab: [CSRF vulnerability](https://portswigger.net/web-security/csrf) with no defense
## This lab's email change functionality is vulnerable to CSRF.

To solve the lab, craft some HTML that uses a [CSRF attack](https://portswigger.net/web-security/csrf) to change the viewer's email address and upload it to your exploit server.

You can log in to your own account using the following credentials: wiener:peter

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/8b37f652-c95c-4de5-936e-edc0b6441833)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/7f0b9cc2-8e91-44a8-aadc-968141d5f2e2)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/8f0970fb-770d-4180-88c7-02fc700b2e77)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/6a04b14b-95ac-4e04-93d0-08d69a1cdd76)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/d25ea165-08f8-4be5-bf53-921bcb7bb68f)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/9a993702-8518-4f70-b818-4689b9c61d67)

# Lab: CSRF where token validation depends on request method
## This lab's email change functionality is vulnerable to CSRF. It attempts to block CSRF attacks, but only applies defenses to certain types of requests.

To solve the lab, use your exploit server to host an HTML page that uses a [CSRF attack](https://portswigger.net/web-security/csrf) to change the viewer's email address.

You can log in to your own account using the following credentials: wiener:peter


![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/c4f199ae-eec4-4c0e-b4d8-f29f2612357d)

`` Send the request to Burp Repeater and observe that if you change the value of the csrf parameter then the request is rejected. ``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/085632dc-82a8-4eb4-9b47-43292540d5ba)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/f21e43cf-9ebf-4e91-becc-9b03570857df)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/5fdf6923-eba5-4704-8bdf-492b57e0ebd3)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/d72cd81a-5fe8-47b2-a91b-89e748f7f115)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/566821e7-48e3-419d-a10c-131a4c9c080b)

``Change the email address in your exploit so that it doesn't match your own.``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/27a4e29a-e9d7-4655-b17d-6ec5b25845a4)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/c6084a8f-75bf-4fc5-a77b-8da6a8233d6c)

