# Lab: Basic SSRF against the local server
## This lab has a stock check feature which fetches data from an internal system.

To solve the lab, change the stock check URL to access the admin interface at http://localhost/admin and delete the user carlos.

``Browse to /admin and observe that you can't directly access the admin page.``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/a5d77f76-f1a7-4009-81e3-fbeee1093026)

``http://localhost/admin``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/2c1324c8-5009-4b1e-973b-7adb164b1ab1)

``http://localhost/admin/delete?username=carlos``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/5cd87b69-0d08-4014-a306-ca8289f3042e)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/ca3f5dd7-2008-4feb-bcca-852f93e32f90)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/44a41649-345c-4164-970b-ee51fa6c38ff)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/1b6fb726-cebb-429d-8ded-bed14d6f511a)


# Lab: Basic [SSRF](https://portswigger.net/web-security/ssrf) against another back-end system
## This lab has a stock check feature which fetches data from an internal system.

To solve the lab, use the stock check functionality to scan the internal 192.168.0.X range for an admin interface on port 8080, then use it to delete the user carlos.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/e1ce308e-9fa4-4041-9ac3-7c6c176b58d7)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/005126e2-ccff-475a-aba7-515b0565210b)

``Click "Clear §", change the stockApi parameter to http://192.168.0.1:8080/admin then highlight the final octet of the IP address (the number 1), click "Add §".``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/01b03569-e5fb-483f-b5ac-435e27b1609c)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/54d2f78a-1c44-4ba2-8e8a-c82f038b6f90)

``START ATTACK``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/8fafef8f-394f-4da5-8bac-0c0349c18b89)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/12679fb7-d6e0-4974-8d28-453f7a1b5fbb)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/02d332a9-5170-43b0-8538-03226ad8cab0)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/aba7a4f1-a8e9-4420-b5f9-7d283ec21eb5)

# Lab: [Blind SSRF](https://portswigger.net/web-security/ssrf/blind) with out-of-band detection
## This site uses analytics software which fetches the URL specified in the Referer header when a product page is loaded.

To solve the lab, use this functionality to cause an HTTP request to the public Burp Collaborator server.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/589d6d26-7ae8-435e-ad3d-43c8d95555d2)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/4be2a807-3304-4da3-b5a8-41d79961eabe)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/3b20c8ac-b77e-4fc9-b29f-1ac14c975042)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/a186b197-07b7-4501-92f8-59bcc6156692)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/57d6528c-5b5d-4dcf-8061-a6902b8270d4)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/eb2dd6ad-6740-433a-8796-51705f5942ed)



