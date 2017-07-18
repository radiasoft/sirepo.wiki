### Motivation:
----
By default, Sirepo identifies users by the cookies saved in a browser, and therefore it is possible that you may lose
all your calculations if the browser's cache/cookies were cleaned, or if you use another browser to access the Sirepo 
server. When the calculations you are doing are important and should be referenced in the future, it is highly 
recommended to log in the Sirepo server and to [backup your data](Backup-SRW-Sirepo-simulations).

A user can use the GitHub credentials to authenticate at a Sirepo server if the authentication feature is enabled and 
configured on that server. The user will benefit from accessing all his/her simulations from any browser &mdash; the 
simulation will never be lost if the browser's cache is cleaned, or if the user switches to another browser.

### Steps to authenticate:
----
- Go to a server, e.g., https://beta.sirepo.com.
- Select SRW by clicking <kbd>SRW</kbd> button.
- On the opened SRW main page click <kbd>Expert users only</kbd>.
- In the upper-right corner click on the user icon, and click <kbd>Sign in with GitHub</kbd> button:
![Sign in with GitHub](images/auth/sign_in_with_github.png)
- On the next page you will be required to enter GitHub login/password:
![GitHub auth page](images/auth/github_auth_page.png)
- If you use the two-factor authentication (2FA), then you will be asked to enter your code:
![Two-factor authentication](images/auth/2FA.png)
- You are all set &mdash; your GitHub icon should appear instead of the anonymous user icon:
![Authenticated](images/auth/authenticated.png)
All saved simulations should appear.
