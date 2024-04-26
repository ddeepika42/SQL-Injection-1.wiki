# Lab: [Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/reflected) into HTML context with nothing encoded
## This lab contains a simple [reflected cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/reflected) vulnerability in the search functionality.

To solve the lab, perform a cross-site scripting attack that calls the alert function.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/db212747-c694-43c7-aa10-eb5fc993c1ad)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/71485310-1e22-4863-811b-8bbd471a9b43)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/3561ea25-7d84-45b5-9c9a-096c02c7096f)

# Lab: [Stored XSS](https://portswigger.net/web-security/cross-site-scripting/stored) into HTML context with nothing encoded
## This lab contains a [stored cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/stored) vulnerability in the comment functionality.

To solve this lab, submit a comment that calls the alert function when the blog post is viewed.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/7d7d75c9-7274-4033-af27-1be9c51f6ff1)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/190231b9-1791-47be-85d6-a367cd4f84c5)

# Lab: [DOM XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based) in document.write sink using source location.search
## This lab contains a [DOM-based cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/dom-based) vulnerability in the search query tracking functionality. It uses the JavaScript document.write function, which writes data out to the page. The document.write function is called with data from location.search, which you can control using the website URL.

To solve this lab, perform a cross-site scripting attack that calls the alert function.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/ddcc0656-8ac5-4bcf-ab48-988a6f31c0ca)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/bc50b9a9-e6aa-4112-96ff-863d7c2be28e)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/aff3f154-c3d9-45f0-90ef-cf854cad7e7b)

# Lab: [DOM XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based) in innerHTML sink using source location.search
## This lab contains a [DOM-based cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/dom-based) vulnerability in the search blog functionality. It uses an innerHTML assignment, which changes the HTML contents of a div element, using data from location.search.

To solve this lab, perform a cross-site scripting attack that calls the alert function.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/1b9baf1e-6e71-4104-8ab8-6a9756383af3)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/1b9baf1e-6e71-4104-8ab8-6a9756383af3)

# Lab: [DOM XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based) in jQuery anchor href attribute sink using location.search source
## This lab contains a [DOM-based cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/dom-based) vulnerability in the submit feedback page. It uses the jQuery library's $ selector function to find an anchor element, and changes its href attribute using data from location.search.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/a8855c6a-7423-44da-855e-e58da8555775)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/2f8355a5-5ffc-434f-b009-891489485252)

# Lab: [DOM XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based) in jQuery selector sink using a hashchange event
## This lab contains a [DOM-based cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/dom-based) vulnerability on the home page. It uses jQuery's $() selector function to auto-scroll to a given post, whose title is passed via the location.hash property.

To solve the lab, deliver an exploit to the victim that calls the print() function in their browser.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/5c5e17af-3254-4f5d-a913-df3adca5ffee)

``Open exploit server from lab banner ``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/778699f2-4e3f-4d4b-ad2c-cf830e32620e)

`` store the exploit and view ``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/2da12cc9-eb9a-4cf5-b6f9-cfd6c28509c1)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/117583af-69d0-4f1a-ac38-cb31b6070033)

``deliver to victim``
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/70797efd-c71d-41cf-b5a3-09cd8e144a12)

# Lab: [DOM XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based) in document.write sink using source location.search inside a select element
## This lab contains a [DOM-based cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/dom-based) vulnerability in the stock checker functionality. It uses the JavaScript document.write function, which writes data out to the page. The document.write function is called with data from location.search which you can control using the website URL. The data is enclosed within a select element.

To solve this lab, perform a cross-site scripting attack that breaks out of the select element and calls the alert function.



``REFLECTED``

# Lab: [Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/reflected) into attribute with angle brackets HTML-encoded
## This lab contains a [reflected cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/reflected) vulnerability in the search blog functionality where angle brackets are HTML-encoded. To solve this lab, perform a cross-site scripting attack that injects an attribute and calls the alert function.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/66a31315-f1c3-4c34-bfc4-3906fce4b22d)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/a0284c90-cae7-4759-b888-c98f66ed3180)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/e10d362f-5f78-4856-ad9a-21494dfe2694)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/32ebf4ff-31a7-4247-99f6-adc1b176d045)

# Lab: [Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/reflected) into a JavaScript string with angle brackets HTML encoded
## This lab contains a [reflected cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/reflected) vulnerability in the search query tracking functionality where angle brackets are encoded. The reflection occurs inside a JavaScript string. To solve this lab, perform a cross-site scripting attack that breaks out of the JavaScript string and calls the alert function.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/6abf83f8-57d9-4d6d-b833-5c6472ee9d13)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/2fab1e3d-7f3b-4534-8e76-6972ae9c6d3e)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/6a078763-303a-47e2-b9e6-720d73c7836b)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/6299238b-d050-46d5-a744-dd264467cac3)

# Lab: Reflected [DOM XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based)
## This lab demonstrates a reflected DOM vulnerability. Reflected DOM vulnerabilities occur when the server-side application processes data from a request and echoes the data in the response. A script on the page then processes the reflected data in an unsafe way, ultimately writing it to a dangerous sink.

To solve this lab, create an injection that calls the alert() function.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/965dd5fd-73e0-40a5-8057-393c6960fdcc)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/7e94a2e7-acef-41d2-88af-78933a76db2d)









``Stored``
# Lab: [Stored XSS](https://portswigger.net/web-security/cross-site-scripting/stored) into anchor href attribute with double quotes HTML-encoded
## This lab contains a [stored cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/stored) vulnerability in the comment functionality. To solve this lab, submit a comment that calls the alert function when the comment author name is clicked.

*Post a comment with a random alphanumeric string in the "Website" input, then use Burp Suite to intercept the request and send it to Burp Repeater.*
- Make a second request in the browser to view the post and use Burp Suite to intercept the request and send it to Burp Repeater.
- Observe that the random string in the second Repeater tab has been reflected inside an anchor href attribute.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/99d30fe0-f060-4ea3-bf2a-e6d2813e6b52)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/a0fc905c-dfc6-4a04-976d-c02f8150d232)

``Go back to the home page and redirect the burp ``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/3daa9413-041d-4851-8a3e-0b7357b09e10)

``Response will get redirected``

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/ac4ea5d5-504a-4794-bf19-3d5f8e52d203)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/522794a4-9271-4dd0-97fa-48a5838da3ef)


# Lab: DOM XSS in document.write sink using source location.search inside a select element
## This lab contains a DOM-based cross-site scripting vulnerability in the stock checker functionality. It uses the JavaScript document.write function, which writes data out to the page. The document.write function is called with data from location.search which you can control using the website URL. The data is enclosed within a select element.

To solve this lab, perform a cross-site scripting attack that breaks out of the select element and calls the alert function.


![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/ccb95150-1473-472b-98bf-cec3cd3a7ccf)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/573cd43f-f1e9-483b-a525-03a3c646b63a)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/15f614d3-f698-4a5c-8bc6-ed2b578d17ca)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/b766db05-4446-4976-87bd-10fc3f0ead4e)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/611c9494-8f54-4547-b3e1-e353fb7d0ff9)


# Lab: DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded
## This lab contains a DOM-based cross-site scripting vulnerability in a AngularJS expression within the search functionality.

AngularJS is a popular JavaScript library, which scans the contents of HTML nodes containing the ng-app attribute (also known as an AngularJS directive). When a directive is added to the HTML code, you can execute JavaScript expressions within double curly braces. This technique is useful when angle brackets are being encoded.

To solve this lab, perform a cross-site scripting attack that executes an AngularJS expression and calls the alert function

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/6851d4ef-c52b-4b8e-a87f-79373ac192af)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/684557bd-a11c-4466-92b8-274f83b78863)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/8336a63c-4763-4ca9-a4de-4d0b9efee6f5)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/697a48a9-6bd1-4c8d-b094-12e6e34343db)


# Lab: Reflected DOM XSS
## This lab demonstrates a reflected DOM vulnerability. Reflected DOM vulnerabilities occur when the server-side application processes data from a request and echoes the data in the response. A script on the page then processes the reflected data in an unsafe way, ultimately writing it to a dangerous sink.

To solve this lab, create an injection that calls the alert() function.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/52ed7820-afe3-40a7-9768-60d6833de329)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/3554f438-4fb1-4f88-b83d-60f0b86bfb5d)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/6d11fbdc-50f7-4a63-8871-24aaf2a68271)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/9cfbde51-fef5-4743-bb84-4844c7bc4d75)


# Lab: Stored DOM XSS
## This lab demonstrates a stored DOM vulnerability in the blog comment functionality. To solve this lab, exploit this vulnerability to call the alert() function

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/d3879566-c59b-4402-ad00-a3108f2c8dbb)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/56772d4c-2537-4958-89be-abb13391dcd1)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/84c5d19c-38bd-4fc7-9001-3315f989ab25)


# Lab: Reflected XSS into HTML context with most tags and attributes blocked
## This lab contains a reflected XSS vulnerability in the search functionality but uses a web application firewall (WAF) to protect against common XSS vectors.

To solve the lab, perform a cross-site scripting attack that bypasses the WAF and calls the print() function.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/ff65ce36-8a02-47b6-bcbf-7827e0de8f0b)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/0e2c20ff-e6a2-4eb3-a384-f2a6cba7c60f)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/5f78b47a-e1a4-47d3-bad5-cbfdf270898c)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/ee08a742-0e19-46cb-9885-946e9fb5f5f6)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/266f866e-b2ce-4951-8e99-5a0630d5da9c)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/26a9ace7-bb0b-4b15-b52f-6cced15ac4af)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/a6f0dfe7-0fea-444a-99b6-7721c4b536c9)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/0ae3ede3-73cf-4ad9-a79b-0096edbab857)


# Lab: Reflected XSS into HTML context with all tags blocked except custom ones
## This lab blocks all HTML tags except custom ones.

To solve the lab, perform a cross-site scripting attack that injects a custom tag and automatically alerts document.cookie.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/ab918b36-d599-4c50-9d6d-9ffe684cc79f)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/cf030121-c276-4dff-ac6d-91ee940015bc)


# Lab: Reflected XSS with some SVG markup allowed
## This lab has a simple reflected XSS vulnerability. The site is blocking common tags but misses some SVG tags and events.

To solve the lab, perform a cross-site scripting attack that calls the alert() function.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/894c6b4c-1e27-48e7-9f6c-25c37b99063c)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/3160dca2-773a-4a72-b75b-e31df39e69ba)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/1693b619-228b-4ddc-aab9-b0f7be9ec7e8)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/f03d66ef-da7b-4f8a-9ddb-a750e2dc28fb)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/118bdeb3-9ef5-44d5-ae00-2e2f044ca0ac)


# Lab: Reflected XSS in canonical link tag
## This lab reflects user input in a canonical link tag and escapes angle brackets.

To solve the lab, perform a cross-site scripting attack on the home page that injects an attribute that calls the alert function.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/1ff0123f-a866-4fc9-b76a-b730b80c1413)


# Lab: Reflected XSS into a JavaScript string with single quote and backslash escaped
## This lab contains a reflected cross-site scripting vulnerability in the search query tracking functionality. The reflection occurs inside a JavaScript string with single quotes and backslashes escaped.

To solve this lab, perform a cross-site scripting attack that breaks out of the JavaScript string and calls the alert function.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/863d5972-f320-4fda-b206-571291fecdfd)

# Lab: Reflected XSS into a JavaScript string with angle brackets and double quotes HTML-encoded and single quotes escaped
## This lab contains a reflected cross-site scripting vulnerability in the search query tracking functionality where angle brackets and double are HTML encoded and single quotes are escaped.

To solve this lab, perform a cross-site scripting attack that breaks out of the JavaScript string and calls the alert function.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/c635e384-3b7d-4716-b224-eb82a0623036)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/b068c5c4-cd4b-4ef2-9cc7-a03736cbb22b)


# Lab: Stored XSS into onclick event with angle brackets and double quotes HTML-encoded and single quotes and backslash escaped
## This lab contains a stored cross-site scripting vulnerability in the comment functionality.

To solve this lab, submit a comment that calls the alert function when the comment author name is clicked

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/0c298387-738b-4405-a3ec-7a5ac2787445)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/93a296e2-a232-408d-b241-a2441efb3a8e)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/d0819cb9-b685-4987-a7f5-f59dc1d2330f)

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/0dae03bc-076b-4174-9dc9-a6b37a21314e)


# Lab: Reflected XSS into a template literal with angle brackets, single, double quotes, backslash and backticks Unicode-escaped
## This lab contains a reflected cross-site scripting vulnerability in the search blog functionality. The reflection occurs inside a template string with angle brackets, single, and double quotes HTML encoded, and backticks escaped. To solve this lab, perform a cross-site scripting attack that calls the alert function inside the template string.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/fb3e7d1b-5cb5-4939-87a2-3095e78865e3)






