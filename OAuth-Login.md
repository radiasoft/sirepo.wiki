OAuth support is controlled by three config/environment variables:

```
export SIREPO_SERVER_OAUTH_LOGIN=True
export SIREPO_OAUTH_GITHUB_KEY=<github app client id>
export SIREPO_OAUTH_GITHUB_SECRET=<github app client secret>
```

To create a new GitHub app, visit: 

https://github.com/settings/developers

and select "Register a new application". For the "Authorization callback URL", use your server:port with the path "github/oauth-authorized". For example, if you are running a dev server on localhost:8000, use the URL:

http://localhost:8000/github/oauth-authorized

