# Lab: Unprotected admin functionality
## This lab has an unprotected admin panel.

Solve the lab by deleting the user carlos

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/46f60364-8866-4c96-a9f3-b7a95ba85d62)

``Now we need to bypass this page and directly access the admin page.``

``For that we tried accessing it using /admin but not worked.``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/5748c112-e729-4c2e-abec-7e262cf52f93)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/1245152a-deed-4a4b-8ad7-9edd9562a5fe)

``In the URL bar, replace /robots.txt with /administrator-panel to load the admin panel.``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/87684984-3ce1-415f-a1b6-cc979290e2ae)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/739e34b4-65c7-4048-b2e5-ae2862902edb)


# Lab: Unprotected admin functionality with unpredictable URL
## This lab has an unprotected admin panel. It's located at an unpredictable location, but the location is disclosed somewhere in the application.

Solve the lab by accessing the admin panel, and using it to delete the user carlos.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/655625ba-690b-48a5-9acd-6eee49b9ba35)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/784e3ffd-25b9-4ec2-b805-1a375d2062e5)

``/admin-tz8zuc``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/1efbde03-edf7-4aad-98a6-9683c6daaf69)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/4866f5ab-dda4-4eb0-a650-a5effc715dce)


# Lab: User role controlled by request parameter
## This lab has an admin panel at /admin, which identifies administrators using a forgeable cookie.

Solve the lab by accessing the admin panel and using it to delete the user carlos.

You can log in to your own account using the following credentials: wiener:peter

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/2bf90d4c-d7c3-4f13-9b75-e2bc750f93ee)

``We need to get admin privilage to delete the user carlos. So first we try /admin and observe that you can't access the admin panel``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/5ab94c77-6933-417c-9225-cf7e01131c37)

``It says we can view only if we are admin. We have a login credential wiener:peter lets try with that.``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/3839f706-5f34-4a6e-bf0b-aec1b16285f9)

- Logged in but admin panel is not visible.

- So we need to check the request we made while login.

``In POST request-``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/d4035ac7-26b6-44d4-9542-860ffa385475)

- We will change this to True in GET request and try to get admin panel.

- In GET request-

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/c1f8d52b-a24e-4867-8d7b-3dac9a820de9)

``We searched but the admin panel is not given, now we will send the get request to repeter and change the Admin=true.``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/e011fd4f-6577-4ab0-bb64-9f1ea0baf0f3)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/9ed2db0e-2ac0-49d8-9cbd-5774f6de3c22)

``Now admin panel is visble now send this request and access the admin privilage.``

``For that select inspect go to application then go to cookie and change from admin= false to admin= true .``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/eb1602a7-784b-4a56-a5cd-df6f66eb9f16)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/29f94fd5-857b-4625-8a03-ca9cea2bc59f)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/526f6225-8857-483a-a877-0d92d5e41e0c)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/1bb30349-cdd1-4ebf-b55f-ef3f7db37f16)


# Lab: User role can be modified in user profile
## This lab has an admin panel at /admin. It's only accessible to logged-in users with a roleid of 2.

Solve the lab by accessing the admin panel and using it to delete the user carlos.

You can log in to your own account using the following credentials: wiener:peter

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/0b1edb33-a6a1-4565-8fe1-c514f1439d96)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/6459a3dd-5e7e-4afa-8436-de06b56662d8)

``The response contains your role ID.``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/d351f12c-17c4-45ae-9cb5-98c70cf3c7b9)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/50859e45-9d30-4b20-a7c4-99057ca1490d)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/46428dd3-70a3-491b-8a74-a0ade87dd7ed)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/f5af06ca-d99f-4878-8102-880f664f6d37)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/3b1ff134-b16a-465e-a925-e51b8a739b0d)


# Lab: User ID controlled by request parameter
## This lab has a horizontal privilege escalation vulnerability on the user account page.

To solve the lab, obtain the API key for the user carlos and submit it as the solution.

You can log in to your own account using the following credentials: wiener:peter

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/47858c90-6b55-4905-9886-be161023f089)

``We need to get admin privilage to delete the user carlos. So first we try /admin and observe that you can't access the admin panel.``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/8e4605aa-57b3-4238-b22a-4bc2b82eff18)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/2f961672-2051-4624-b53a-969c194d7905)

``change id carlos``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/1f832ddf-4e01-420e-bdfa-3e7616552f41)

``API: a20lKKIrD7x8HJUEFQhoKK1Hc0HriP``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/4fe92e0a-c74c-4d07-8d8f-7af784bbed70)

# Lab: User ID controlled by request parameter, with unpredictable user IDs
## This lab has a horizontal privilege escalation vulnerability on the user account page, but identifies users with GUIDs.

To solve the lab, find the GUID for carlos, then submit his API key as the solution.

You can log in to your own account using the following credentials: wiener:peter

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/4ad944ab-097a-436f-aa6f-523ac904ec1e)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/0d413219-a8ba-4332-a3fd-5d524451002a)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/009627e6-6b7e-4693-bf59-18971e735a6e)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/1e93403c-d1d1-4be6-b0d0-5033b1c5be8f)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/9371ee06-cf9e-4024-b7a5-0daa86c1b1a4)


# Lab: User ID controlled by request parameter with data leakage in redirect
## This lab contains an [access control](https://portswigger.net/web-security/access-control) vulnerability where sensitive information is leaked in the body of a redirect response.

To solve the lab, obtain the API key for the user carlos and submit it as the solution.

You can log in to your own account using the following credentials: wiener:peter


![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/fec74bae-bda7-41fd-ace2-14c2f70fc754)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/2080bbf5-5e5b-4bfa-9265-e6ab304fee9d)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/7c4c2fc7-b4d9-419d-8429-44efdfe06b11)

``API: g9UmqhrKq4Hr3JVCca7GPipJHJZQBrR3``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/fdaddd72-de6c-4172-8682-4d17c2f11db7)


# Lab: User ID controlled by request parameter with password disclosure
## This lab has user account page that contains the current user's existing password, prefilled in a masked input.

To solve the lab, retrieve the administrator's password, then use it to delete the user carlos.

You can log in to your own account using the following credentials: wiener:peter

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/4041725b-edcd-4f91-a5bb-3ca76566f065)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/4a5a1ac6-ca71-4ab9-9df6-79cdb5e4c4b1)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/7410b9a9-b39b-4e7c-a55c-66d8fbee9370)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/11ff39ba-f7ce-4ec0-a1ae-2f2d64ad40a7)


# Lab: [Insecure direct object references](https://portswigger.net/web-security/access-control/idor)
## This lab stores user chat logs directly on the server's file system, and retrieves them using static URLs.

Solve the lab by finding the password for the user carlos, and logging into their account.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/b886df90-ff0f-48e3-a4bf-93fafa0c1c18)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/1b510153-aa6f-4582-a4b4-e0060a2a653e)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/08711986-7778-4918-9cb1-51f06098a982)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/ea176880-78ae-46e2-ba12-6160183bdcab)


