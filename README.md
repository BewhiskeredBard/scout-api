# scout-api
An unofficial JavaScript library for the Scout security system API.

[![build status](https://img.shields.io/github/actions/workflow/status/BewhiskeredBard/scout-api/build.yml?branch=master)](https://github.com/BewhiskeredBard/scout-api/actions?query=workflow%3ABuild)
[![test coverage](https://img.shields.io/codecov/c/github/BewhiskeredBard/scout-api)](https://codecov.io/gh/BewhiskeredBard/scout-api)
[![npm version](https://img.shields.io/npm/v/scout-api)](https://www.npmjs.com/package/scout-api)
[![npm downloads](https://img.shields.io/npm/dw/scout-api)](https://www.npmjs.com/package/scout-api)
[![license](https://img.shields.io/npm/l/scout-api)](https://www.npmjs.com/package/scout-api)

## Basic usage

Install the package in a Node.js 18 or newer project.

```sh
npm install scout-api
```

### Sign in and read your profile

Set `SCOUT_EMAIL` and `SCOUT_PASSWORD` in your environment for your own Scout account.
Save this example as `profile.cjs` and run `node profile.cjs`. It signs in and prints
your first name. The API methods return Axios responses, so the result is in `data`.

```js
const { AuthenticationApi, Configuration, UnauthenticatedApi } = require('scout-api');

async function main() {
    const { SCOUT_EMAIL: email, SCOUT_PASSWORD: password } = process.env;
    if (!email || !password) {
        console.error('Set SCOUT_EMAIL and SCOUT_PASSWORD first.');
        process.exitCode = 1;
        return;
    }

    const { data: session } = await new UnauthenticatedApi().login({ email, password });
    const client = new AuthenticationApi(new Configuration({ apiKey: session.jwt }));
    const { data: member } = await client.getMember();
    console.log(member.fname);
}

main().catch(() => {
    console.error('Could not load your Scout profile.');
    process.exitCode = 1;
});
```

Keep passwords and session tokens private. A full Axios error can include request
headers or the login request body.

### Reuse a session in a long-running application

For repeated calls, replace the `session` and `client` lines inside `main()` with
the following code. Reuse the client across requests.

```js
const { AuthenticatorFactory } = require('scout-api');
const auth = new AuthenticatorFactory().create({ email, password });
const client = new AuthenticationApi(new Configuration({ apiKey: () => auth.getToken() }));
```

The first call signs in. The authenticator caches the token for 24 hours by
default, then signs in again on the next call. Its cache timer keeps Node.js
running, so the first example is a better fit for a short script.
