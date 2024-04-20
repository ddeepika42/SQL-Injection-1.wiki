# Lab: Blind [OS command injection](https://portswigger.net/web-security/os-command-injection) with time delays
## This lab contains a blind OS command injection vulnerability in the feedback function.

The application executes a shell command containing the user-supplied details. The output from the command is not returned in the response.

To solve the lab, exploit the blind OS command injection vulnerability to cause a 10 second delay.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/c9439bc3-9685-44ce-b1f1-658f220aa974)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/7ad7f774-f7c0-45c4-9bdb-d651aebee9b6)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/a8a03138-a9ad-4576-b313-402659ffbf4c)

## Lab: Blind [OS command injection](https://portswigger.net/web-security/os-command-injection) with output redirection
## This lab contains a blind OS command injection vulnerability in the feedback function.

The application executes a shell command containing the user-supplied details. The output from the command is not returned in the response. However, you can use output redirection to capture the output from the command. There is a writable folder at:

/var/www/images/
The application serves the images for the product catalog from this location. You can redirect the output from the injected command to a file in this folder, and then use the image loading URL to retrieve the contents of the file.

To solve the lab, execute the whoami command and retrieve the output.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/142dcffb-0b07-41e7-a4a0-6d2177920f48)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/89653d74-f26b-4276-b4cd-f13fc3b28d82)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/47327700-5c0e-4dbc-b248-80520baca0b3)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/a11a05f5-9b22-44d7-9394-1d9c67d90636)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/17d56462-7593-428a-a7b0-7001d5c35db5)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/0c346eb0-676e-4603-9d5b-4f3226153bca)

# Lab: Blind OS [command injection](https://portswigger.net/web-security/os-command-injection) with out-of-band interaction
## This lab contains a blind OS command injection vulnerability in the feedback function.

The application executes a shell command containing the user-supplied details. The command is executed asynchronously and has no effect on the application's response. It is not possible to redirect output into a location that you can access. However, you can trigger out-of-band interactions with an external domain.

To solve the lab, exploit the blind OS command injection vulnerability to issue a DNS lookup to Burp Collaborator.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/09ebae41-54e8-4c65-9fef-d1b7a52c0cbc)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/953f63d2-c55c-409a-9315-6c0286ce90e8)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/70ee7c07-ae66-4204-b357-16ed690f07d8)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/0e8ff066-75eb-4a5e-951b-5c110645ec54)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/eb21b4f4-087a-405b-9267-9c3a5aef6197)

# Lab: Blind [OS command injection](https://portswigger.net/web-security/os-command-injection) with out-of-band data exfiltration
## This lab contains a blind OS command injection vulnerability in the feedback function.

The application executes a shell command containing the user-supplied details. The command is executed asynchronously and has no effect on the application's response. It is not possible to redirect output into a location that you can access. However, you can trigger out-of-band interactions with an external domain.

To solve the lab, execute the whoami command and exfiltrate the output via a DNS query to Burp Collaborator. You will need to enter the name of the current user to complete the lab.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/b7d54780-57cd-4bcf-bd22-2db9e4c0f7c6)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/7f88a5ab-cf46-44fa-8418-e60559708c5f)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/c159e598-196b-41c4-ab17-6c5a575bf60c)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/a2817765-d148-49fb-a88c-6bc827b52795)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/705e9547-f0d1-4bb4-8a6d-1c97fa0ef5ef)








