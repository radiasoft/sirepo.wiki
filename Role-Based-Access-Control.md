### Intro

Sirepo supports proprietary simulation types with three types of role-based authorization modes:

- Command line authorization
- Email-triggered moderation
- OAuth authentication

### Command line authorization

The simplest mode of role-based authorization is to give users roles
on the command line. There are two steps to enable this:

- configuring the proprietary simulation types
- adding roles for allowed users

#### Configure Sirepo proprietary simulation types

To set up this mode of authentication, you pass
the environment variable
`$SIREPO_FEATURE_CONFIG_PROPRIETARY_SIM_TYPES` to the sirepo server.

If your server was configured with RSConf, you can simply edit the
file `/srv/sirepo/env` and change the
SIREPO_FEATURE_CONFIG_PROPRIETARY_SIM_TYPES to include the simulation
types that need to be controlled.

For example, to restrict access to `jspec` and `srw`, the line would
in `/srv/sirepo/env` would look like:

```sh
export 'SIREPO_FEATURE_CONFIG_PROPRIETARY_SIM_TYPES=jspec:srw'
```

The colon (`:`) seperates the simulation types.

Then restart sirepo using systemct:

```sh
systemctl restart sirepo
```

#### Give user role(s)

If your server has been configured with RSConf, you can use the
`/srv/sirepo/start` program to execute the command line utility
[sirepo.pkcli.roles](https://git.radiasoft.org/sirepo/blob/master/sirepo/pkcli/roles.py)
with the proper environment:

```sh
/srv/sirepo/start bash sirepo roles add user@example.com sim_type_jspec sim_type_srw
```

This commands gives `user@example.com` the ability to execute `jspec`
and `srw` immediatetly. There is no cache or wait period.

Note: The user must already be registered with Sirepo.

If the user isn't registered, you can ask them to visit the app,
e.g. https://www.sirepo.com/jspec. It will ask them to login. Once
logged in, they will get a forbidden message.

At this point, you can add the role to the user. They get immediate
access once you, when they click on the Simulations list or visit the
app's link, they'll get

#### List a user's roles

You can see what roles a user has with:

```sh
/srv/sirepo/start bash sirepo roles list user@example.com
```

### Email-triggered moderation

Moderation works as follows:

- A user tries to access moderated code
- The user gets a forbidden message.
- An admin gets an email asking them to moderate the user
- The admin clicks on a link, and selects approve, deny, or clarify
  via Sirepo
- In all three cases, the user gets an email with their status.

Moderation requires email authentication to be setup. It also needs
some configuration. The rest is handled in real-time as requests come
in.

### Configure email-triggered moderation

Sirepo must already be set up for email authentication, which includes
SMTP configuration so that the server can send emails.

Two environment variables need to be configured:

- `$SIREPO_FEATURE_CONFIG_MODERATED_SIM_TYPES` - which simulation
  types require approval
- `$SIREPO_AUTH_ROLE_MODERATION_MODERATOR_EMAIL` - where the
   moderation email goes. This is also the address of the email to the
   users so typically this is the site support email address.

If your server was configured with RSConf, you can simply edit the
file `/srv/sirepo/env` and change these values.

For example, to moderate access to `zgoubi`, add the following
lines to `/srv/sirepo/env`:

```sh
export 'SIREPO_FEATURE_CONFIG_MODERATED_SIM_TYPES=zgoubi
export 'SIREPO_AUTH_ROLE_MODERATION_MODERATOR_EMAIL=admin@example.com
```

`admin@example.com` is the email address for the moderators.

### Moderation access request

When an unauthorized user visits a moderated simulation type, they
will be asked to explain why they want access to the code:

[[i/rbac-moderation-request.jpg|alt=moderation request]]

Once they click submitted, they will get a message `Response submitted`.

### Moderation actions

When the user submits an access request, an email is sent to the
configured administrator, e.g. admin@example.com. The email looks something like:

```txt
To: admin@example.com
Subject: zgoubi Access Request

Name: Hermione Granger
Simulation Type: zgoubi
Reason: I would like to learn about polarization dynamics in synchrotrons.
Email: user@example.com
DNS: some-synchrotron.org
IP: 1.2.3.4

To accept or deny:
<link>
```

When the admin clicks on `<link>`, they will be presented with a view something like this:

[[i/rbac-moderation-list.jpg|alt=moderation list]]

There may be multiple users awaiting moderation, but in this case, there's only one.
