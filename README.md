# js-bufflog

> [!WARNING]
> **This repository is no longer maintained.** `@bufferapp/bufflog` now lives in the [buffer-mono](https://github.com/bufferapp/buffer-mono) repository, in `libraries/bufflog`. That version censors personal data in every log line. Do not use the versions on the public npm registry.
>
> buffer-mono publishes the package to GitHub Packages as `@bufferapp/bufflog`. To use it:
>
> 1. Add these lines to the `.npmrc` file of your repository:
>
>    ```ini
>    @bufferapp:registry=https://npm.pkg.github.com
>    //npm.pkg.github.com/:_authToken=${GITHUB_PACKAGES_TOKEN}
>    ```
>
> 2. For local work, set `GITHUB_PACKAGES_TOKEN` to a personal access token with the `read:packages` scope.
> 3. In CI, give the workflow `packages: read` permission, and pass the token to the install step:
>
>    ```yaml
>    env:
>      GITHUB_PACKAGES_TOKEN: ${{ secrets.GITHUB_TOKEN }}
>    ```
>
>    Then add your repository under "Manage Actions access" in the package settings on GitHub.
>
> 4. Install the latest version: `pnpm add @bufferapp/bufflog@latest`.
>
> The default import and the API below still work. The README in `libraries/bufflog` has the current docs.

logger for all javascript and typescript Buffer services

## Install
Follow the steps in the banner above. Without the `.npmrc` lines, the install gets the old package from the public npm registry.

## Usage
```js

// CommonJS style
const Bufflog = require('@bufferapp/bufflog');

// ES6 style
import Bufflog  from "@bufferapp/bufflog";

Bufflog.debug('hello critical', {"some":"stuff"});
Bufflog.info('hello info');
Bufflog.notice('hello notice with context', {"foo":"bar"});
Bufflog.error('hello error');
Bufflog.critical('hello critical');
```

## Log verbosity levels

If you wish to see more logs, simply set the `LOG_LEVEL` to the desired level. Here a list with some use case:

| Levels  | Use case  | Examples  |
|:-:|---|---|
| DEBUG  | Information used for interactive investigation, with no long-term value. Activate it with `LOG_LEVEL=DEBUG`| Printing function names, steps inside a function. |
| INFO | Interesting events. Track the general flow of the application.  Activate it with `LOG_LEVEL=INFO`| User logs in, SQL logs, worker process/delete a message... |
| NOTICE | Uncommon events. **This is the default verbosity level**. |  Missing environment variables, page redirection, pod starting/restarting/terminating, retrying to query an API... |
| WARNING | Exceptional occurrences that are not errors. Undesirable things that are not necessarily wrong. | Use of deprecated APIs,  poor use of an API, unauthorized access, pod restart because of memory limit ... |
| ERROR | Runtime errors. Highlight when the current flow of execution is stopped due to a failure. | Exceptions messages, incorect credentials or permissions...  |
| CRITICAL  | Critical conditions. Describe an unrecoverable application, system crash, or a catastrophic failure that requires immediate attention.  | Application component unavailable, unexpected exception. entire website down, database unavailable ...|


## Add traces to log

A great feature of Datadog is to correlate traces and logs to make troubleshooting easier. 

To take advantage of this, you will need to:
- install the `dd-trace` package 
- import it and init it with `logInjection:true`. 
- BuffLog will append automatically the traces to the logs (only within a request)

```js
// make sure to put those lines at the very beginning of your service
import tracer from "dd-trace";
tracer.init({
    //  will automatically append the traces to BuffLog
    logInjection: true

    // ... all other options...
});
```

## Use bufflog middleware with express
```js
const app = express();
app.use(Bufflog.middleware())
```
