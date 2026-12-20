# JhyalOS community apps

Apps for [JhyalOS](https://github.com/JhyalOS/JhyalOS) that people send in, beyond the ones in its store.

## Use it on your NAS

In **Apps**, under **Discover**, press **Community apps**, then **Use the JhyalOS community catalogue**, and **Use this catalogue**. Or give this address yourself:

```
https://github.com/JhyalOS/community-apps/archive/refs/heads/main.tar.gz
```

The NAS fetches it once a day. It checks each app as it checks the store's: what it asks for, its folders, its rights and its logo. An app that does not pass is left out, and the dialog says why. The apps appear in the store marked **Community, not tested by us**.

> These apps are reviewed before they are merged, but not tried on a test NAS as the store's are. Read what an app asks for before you install it.

## Send in an app

1. Fork this repository and add a folder named after the app's id: lowercase letters, digits and dashes, such as `my-app`.
2. Put three files in it:
   - `jhyal-app.yml`: what the app is and what it needs (below).
   - `compose.yml`: how to run it, in the small part of Compose that JhyalOS accepts.
   - `logo.svg`: the app's own logo, if it has one.
3. Install it on your own NAS from your fork first: in **Community apps**, give your fork's address, such as `https://github.com/YOU/community-apps/archive/refs/heads/BRANCH.tar.gz`. Open the app and use it.
4. Open a pull request. Say what you tried.

An app is merged when:

- it is free to use and its images are published by its own project, or by a well-known packager such as LinuxServer.io;
- its images are pinned to a version, not `latest`;
- it asks for no more than it needs, and gives a reason for each folder and each extra right;
- it is not already in the store.

To change an app, raise its `revision`, so that NASes which have it offer the update.

## The format

What a manifest may ask for:

- `web`: the page that Open goes to. `host` fixes its port on the NAS, for an app that only accepts its own. `plain` keeps it from noticing the proxy in between, for an app that refuses one it was not told about. `secure` is for an app that only works over https: it is opened by name only. `ports`: anything else that must be reachable.
- `web.no_login`: the app lets anyone in, so the owner is told and offered the JhyalOS sign-in in front of it.
- `sso`: how people use their JhyalOS account in the app (see below).
- `memory_mb` and `cpus`: the limit for each of the app's containers.
- `folders`: shared folders, each with a reason. The owner picks them at install; an app sees nothing else on the NAS.
- `secrets`: values made up at install and used as `${NAME}` in settings.
- `elevated`: the NAS's own network, a device, or a named capability, each with a reason the owner reads before agreeing.

`logo.svg` is the app's own logo: a plain drawing of at most 64 KB, with no scripts and nothing fetched from elsewhere. The logos belong to their projects. Apps without one show the first letter of their name.

Raise `revision` when the manifest or the Compose file changes; NASes that have the app then offer it as an update. Pin a database to its major version, because most cannot read an older one's files.

In `compose.yml`, a volume is always a folder of the app's own (`./config:/config`).
`${JHYAL_FILES_UID}` and `${JHYAL_FILES_GID}` stand for the account that owns shared files.

## One account for every app

JhyalOS answers OpenID Connect at the NAS's own address, so an app can ask it
who someone is. An `sso` block says how:

- `kind: env` is for an app that is set up by its settings. `env` is added to
  `service` (the web page's service unless named), and may use
  `${SSO_ISSUER}` (the NAS's address, also the start of
  `/.well-known/openid-configuration`), `${SSO_CLIENT}` (the app's id),
  `${SSO_SECRET}` (made up at install) and `${SSO_APP_URL}` (the app's own
  address, such as `http://photos.nas.local`) or `${SSO_APP_SCHEME}` (its
  `http` or `https`). It is on from the start.
- `kind: header` is for an app that takes the name of whoever JhyalOS let in,
  from the header `Remote-User` (also `Remote-Name`, `Remote-Email` and
  `Remote-Groups`). JhyalOS removes those headers from everything else, and
  the app is only reachable through its name.
- `kind: manual` is for an app whose own settings page wants it typed in.
  `steps` say where; the owner is shown the values.

`callback` lists the pages of the app that people may be sent back to after
signing in, at its name or at the NAS's address and the app's port. `also`
lists whole addresses for its phone apps, such as `app.immich:///oauth-callback`.
`open` lists pages that stay reachable without signing in when JhyalOS asks
before the app opens, for phone apps that bring a password of their own.

People are known by a lasting id (`sub`), their name (`preferred_username`),
an address made from it (`name@nas.local`, only a name, not a mailbox) and
their groups; `admins` is everyone who runs the NAS. Containers of an app
that uses this reach the NAS by its names, `nas.local` and the own domain.

## Licence

The manifests here are under the GNU General Public License, version 3, as JhyalOS is ([LICENSE](LICENSE)). The apps themselves, their names and their logos belong to their projects.
