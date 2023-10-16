Here are some example screenshots of the results of running the deploy script:

A few Screenshots of the result of running deploy:

**Login Screen:**
![Login-Screen|666x500](upload://cXxV7T2e18PMEH39FuPf6Bq7fmG.png)

**Desktop as First Seen:**
![Default-Desktop|666x500](upload://WE8ayVyVMTUAn4Bp75rvo7sZ48.png)

**Clicking OK for Chrome Defaults:**
![Chrome-OK|666x500](upload://ziffe1UL0CFZwHy145znOYYpRbA.png)

**Showing Drives Mounted For Student:**
![Drives-Mounted|666x500](upload://pioewysQhpV9yqhUMsW7RUrWAzx.png)

**Showing ACLS Working:**
![ACLs-Working|666x500](upload://hBuDX5MGHQdRlJOSkUx84qiDW8I.png)

**Showing Their PDrive Share:**
![In-Their-Personal-Drive|666x500](upload://rEIQCbw66vafJAraavIwMOE3niH.png)

The important factor here is, that this is all using Kerberos Tickets.  Access Control Lists work fine on the target shares automatically and there is no need to mount manually or enter a username and password; it is all passthrough.  They have access to the same shares as a Windows machine does.
