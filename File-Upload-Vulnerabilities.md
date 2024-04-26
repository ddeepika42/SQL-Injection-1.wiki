# Lab: Remote code execution via web shell upload
## This lab contains a vulnerable image upload function. It doesn't perform any validation on the files users upload before storing them on the server's filesystem.

To solve the lab, upload a basic PHP web shell and use it to exfiltrate the contents of the file /home/carlos/secret. Submit this secret using the button provided in the lab banner.

You can log in to your own account using the following credentials: wiener:peter

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/54b4b83e-0ec8-4d32-965a-21be1e52e738)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/2845ae05-bc28-4113-8654-05a7014107bf)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/11b5be6e-e9b8-43a8-882b-80aae92f0d86)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/e59364d8-0c1e-4bb1-820d-fd78f408ff16)

``In Burp, go to Proxy > HTTP history. Click the filter bar to open the Filter settings dialog. Under Filter by MIME type, enable the Images checkbox, then apply your changes.``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/603be591-2e8e-41f2-a4be-4071265c84ec)

``In the proxy history, notice that your image was fetched using a GET request to /files/avatars/ And one post request to /my-account/avatar also will be there . Send this two request to Burp Repeater. ``



# Lab: Web shell upload via Content-Type restriction bypass
## This lab contains a vulnerable image upload function. It attempts to prevent users from uploading unexpected file types, but relies on checking user-controllable input to verify this.

To solve the lab, upload a basic PHP web shell and use it to exfiltrate the contents of the file /home/carlos/secret. Submit this secret using the button provided in the lab banner.

You can log in to your own account using the following credentials: wiener:peter

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/c2e52814-5e08-4073-a2e2-32a27f896144)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/9e71c15f-cda6-4ff6-88cd-d9b351939b0f)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/a4025368-70cb-4dd0-8c8b-e42b595743a0)


