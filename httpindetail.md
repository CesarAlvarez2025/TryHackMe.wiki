# _Task 1 - What is HTTP(S)?_


What does HTTP stand for?

>HyperText Transfer Protocol





What does the S in HTTPS stand for?

>secure





On the mock webpage on the right there is an issue, once you've found it, click on it. What is the challenge flag?

>THM{INVALID\_HTTP\_CERT}

Hacemos click en el candando tachado que indica que no tiene certificado la pagina lo cual no es segura

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.59edae68-eb3c-4a47-9ea8-60fcfc8cd791.001.png)


***


# _Task 2- Requests And Responses_

What HTTP protocol is being used in the above example?

>HTTP/1.1



What response header tells the browser how much data to expect?

>Content-Length



***

# _Task 3 -HTTP Methods_

What method would be used to create a new user account?

>post





What method would be used to update your email address?

>put





What method would be used to remove a picture you've uploaded to your account?

>delete





What method would be used to view a news article?

Get


# _Task 4 - HTTP Status Codes_


What response code might you receive if you've created a new user or blog post article?

>201




What response code might you receive if you've tried to access a page that doesn't exist?

>404





What response code might you receive if the web server cannot access its database and the application crashes?

>503





What response code might you receive if you try to edit your profile without logging in first?

>401


# _Task 5  - headers_

What header tells the web server what browser is being used?

>User-Agent





What header tells the browser what type of data is being returned?

>Content-Type





What header tells the web server which website is being requested?

>Host

# _Task 6 – Cookies_

Which header is used to save cookies to your computer?

>Set-Cookie


# _Task 7 - Making Requests_

Make a GET request to /room page

>THM{YOU'RE_IN_THE_ROOM}

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.59edae68-eb3c-4a47-9ea8-60fcfc8cd791.002.png)

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.59edae68-eb3c-4a47-9ea8-60fcfc8cd791.003.png)

Make a GET request to /blog page and set the id parameter to 1
Note: Use the gear button on the right to manage URI parameters

>THM{YOU_FOUND_THE_BLOG}

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.59edae68-eb3c-4a47-9ea8-60fcfc8cd791.004.png)

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.59edae68-eb3c-4a47-9ea8-60fcfc8cd791.005.png)

Make a DELETE request to /user/1 page

>THM{USER_IS_DELETED}

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.59edae68-eb3c-4a47-9ea8-60fcfc8cd791.006.png)

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.59edae68-eb3c-4a47-9ea8-60fcfc8cd791.007.png)

Make a PUT request to /user/2 page with the username parameter set to admin
Note: Use the gear button on the right to manage body parameters

>THM{USER_HAS_UPDATED}

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.59edae68-eb3c-4a47-9ea8-60fcfc8cd791.008.png)

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.59edae68-eb3c-4a47-9ea8-60fcfc8cd791.009.png)

Make a POST request to /login page with the username of thm and a password of letmein
Note: Use the gear button on the right to manage body parameters
>THM{HTTP_REQUEST_MASTER}

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.59edae68-eb3c-4a47-9ea8-60fcfc8cd791.010.png)

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.59edae68-eb3c-4a47-9ea8-60fcfc8cd791.011.png)

![](https://github.com/CesarAlvarez2025/TryHackMe/blob/main/imagenes/Aspose.Words.59edae68-eb3c-4a47-9ea8-60fcfc8cd791.012.png)





















