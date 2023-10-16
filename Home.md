Here are some example screenshots of the results of running the deploy script:

A few Screenshots of the result of running deploy:

**Login Screen:**
![](https://github.com/glenfieldcollege/Zorin-Configuration-public/blob/main/Zorin-Example/Login-Screen.png)

**Desktop as First Seen:**
![](https://github.com/glenfieldcollege/Zorin-Configuration-public/blob/main/Zorin-Example/Default-Desktop.png)

**Clicking OK for Chrome Defaults:**
![](https://github.com/glenfieldcollege/Zorin-Configuration-public/blob/main/Zorin-Example/Chrome-OK.png)

**Showing Drives Mounted For Student:**
![](https://github.com/glenfieldcollege/Zorin-Configuration-public/blob/main/Zorin-Example/Drives-Mounted.png)

**Showing ACLS Working:**
![](https://github.com/glenfieldcollege/Zorin-Configuration-public/blob/main/Zorin-Example/ACLs-Working.png)

**Showing Their PDrive Share:**
![](https://github.com/glenfieldcollege/Zorin-Configuration-public/blob/main/Zorin-Example/In-Their-Personal-Drive.png)

The important factor here is, that this is all using Kerberos Tickets.  Access Control Lists work fine on the target shares automatically and there is no need to mount manually or enter a username and password; it is all passthrough.  They have access to the same shares as a Windows machine does.
