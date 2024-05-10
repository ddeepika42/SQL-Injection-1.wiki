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


# Lab: CSRF where token validation depends on token being present
## This lab's email change functionality is vulnerable to CSRF.

To solve the lab, use your exploit server to host an HTML page that uses a [CSRF attack](https://portswigger.net/web-security/csrf) to change the viewer's email address.

You can log in to your own account using the following credentials: wiener:peter


![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/3da3f079-c973-4f57-bdce-02d064d90ce5)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/13a4aa09-55fd-4400-be87-df6fad884e18)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/ed21d787-fdde-4324-a03f-968472f8d682)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/5cc77d42-d1fd-4117-831b-bcdce7827c28)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/614c054f-ee70-4a5d-b358-bb9d3ffce39c)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/9a18c7a4-c35d-44b1-9d45-13c26dacc4f7)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/beaaffd6-b3e1-4b9a-90eb-55b1f60f4805)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/e8e6c269-0a84-4fef-b1ec-41f349ca6ea8)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/fa7e5136-c48d-4a6f-a37d-7438c5026785)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/91c2cd4c-9144-4a3f-9f31-008ef60dc8cf)


# Lab: CSRF where token is not tied to user session
## This lab's email change functionality is vulnerable to CSRF. It uses tokens to try to prevent CSRF attacks, but they aren't integrated into the site's session handling system.

To solve the lab, use your exploit server to host an HTML page that uses a [CSRF attack](https://portswigger.net/web-security/csrf) to change the viewer's email address.

You have two accounts on the application that you can use to help design your attack. The credentials are as follows:

wiener:peter
carlos:montoya

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/e05093e1-dbdb-416c-ac27-1701454f6924)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/bcc99750-d88d-4755-86a1-469366728582)

``Note csrf toke:twNTiyY3vJnT9yOzYNsiIbKT1WmH141L``
``open private browser and open an account``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/14fc6b3e-e298-4b48-81f1-e45daffac336)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/bfbf5236-f8a8-4eac-8c0c-46fa5d56df7e)

orlbdM4plg90bz2EPqefV001tNviHNfl

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/4ec124ea-a26c-440f-852d-aa122c0400bb)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/920edcec-4e13-4cae-99b9-b1b47565218f)

## CSRF completed labs:
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/78508e59-b794-410e-82f7-e31013cd51dd)

