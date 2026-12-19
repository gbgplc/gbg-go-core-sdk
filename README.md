# @gbg/go-core

Developer-friendly & type-safe Typescript SDK specifically catered to leverage _@gbg/go-core_ API.

[![Built by Speakeasy](https://img.shields.io/badge/Built_by-SPEAKEASY-374151?style=for-the-badge&labelColor=f3f4f6)](https://www.speakeasy.com/?utm_source=@gbg/go-core&utm_campaign=typescript)
[![License: MIT](https://img.shields.io/badge/LICENSE_//_MIT-3b5bdb?style=for-the-badge&labelColor=eff6ff)](https://opensource.org/licenses/MIT)

> [!IMPORTANT]
> **Upgrading?** 0.2.0 is a breaking release. If you are on `0.2.0-alpha.0`,
> note that the base URL includes `/v2/captain` again, as it did in 0.1.x, so a
> bare host now gets a 404. See [CHANGELOG.md](./CHANGELOG.md) for the full list
> and the known gaps.

<!-- Start Summary [summary] -->
## Summary

GBG GO Journey API: GBG GO API for orchestrating identity verification journeys.
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [@gbg/go-core](#gbggo-core)
  * [SDK Installation](#sdk-installation)
  * [Requirements](#requirements)
  * [SDK Example Usage](#sdk-example-usage)
  * [Authentication](#authentication)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Standalone functions](#standalone-functions)
  * [Retries](#retries)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
  * [Custom HTTP Client](#custom-http-client)
  * [Analytics](#analytics)
  * [Authenticating interaction calls](#authenticating-interaction-calls)
  * [Error handling notes](#error-handling-notes)
  * [Debug logging and sensitive data](#debug-logging-and-sensitive-data)
  * [Debugging](#debugging)
* [Development](#development)
  * [Maturity](#maturity)
  * [Contributions](#contributions)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

The SDK can be installed with either [npm](https://www.npmjs.com/), [pnpm](https://pnpm.io/), [bun](https://bun.sh/) or [yarn](https://classic.yarnpkg.com/en/) package managers.

### NPM

```bash
npm add @gbg/go-core
```

### PNPM

```bash
pnpm add @gbg/go-core
```

### Bun

```bash
bun add @gbg/go-core
```

### Yarn

```bash
yarn add @gbg/go-core
```

> [!NOTE]
> This package is published with CommonJS and ES Modules (ESM) support.
<!-- End SDK Installation [installation] -->

<!-- Start Requirements [requirements] -->
## Requirements

For supported JavaScript runtimes, please consult [RUNTIMES.md](RUNTIMES.md).

### Lazy operation loading in Node.js

The `/node` entry point and its lazy SDK classes are generated for every SDK. No `gen.yaml` flag is needed; Node.js applications opt in to loading operation functions on first use by changing their import:

```typescript
import { Go } from "@gbg/go-core/node";

const sdk = new Go();
```

The `/node` entry point keeps the same method signatures, pagination behaviour, and response helpers. Operation modules load through dynamic imports when a method is called. Models and error classes are shared with the standard entry points, rather than bundled into separate copies.

The standard package entry point and SDK subpaths retain their static imports. Keep using those entry points in browser bundles, including IIFE and UMD builds, to avoid dynamic-import chunks. Custom root exports may still load additional modules.

The Node SDK classes live in `src/sdk/*.lazy.ts`. Custom code regions in the standard SDK classes are not copied to these classes; apply any required customisations to their separate regions. Accept-header enums have the same values, but their enum objects are specific to each entry point.

Generated model schemas are constructed synchronously and cached on first use with either entry point. Importing a model does not construct its schema; parsing or inspecting a schema does. This does not require changing the configured Zod version.

`Object.freeze`, `Object.seal`, and `Object.preventExtensions` construct the schema and apply to the cached Zod object. Zod's own restrictions on frozen schemas still apply, including methods that install properties on first access.
<!-- End Requirements [requirements] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```typescript
import { Go } from "@gbg/go-core";

const go = new Go({
  customerAccess: process.env["GO_CUSTOMER_ACCESS"] ?? "",
});

async function run() {
  const result = await go.journeys.start({
    xGbgScenario: "my-scenario",
  });

  console.log(result);
}

run();

```
<!-- End SDK Example Usage [usage] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security scheme globally:

| Name             | Type | Scheme      | Environment Variable |
| ---------------- | ---- | ----------- | -------------------- |
| `customerAccess` | http | HTTP Bearer | `GO_CUSTOMER_ACCESS` |

To authenticate with the API the `customerAccess` parameter must be set when initializing the SDK client instance. For example:
```typescript
import { Go } from "@gbg/go-core";

const go = new Go({
  customerAccess: process.env["GO_CUSTOMER_ACCESS"] ?? "",
});

async function run() {
  const result = await go.journeys.start({
    xGbgScenario: "my-scenario",
  });

  console.log(result);
}

run();

```

### Per-Operation Security Schemes

Some operations in this SDK require the security scheme to be specified at the request level. For example:
```typescript
import { Go } from "@gbg/go-core";

const go = new Go();

async function run() {
  const result = await go.interactions.fetch({}, {
    view: "slim",
  });

  console.log(result);
}

run();

```
<!-- End Authentication [security] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [Addresses](docs/sdks/addresses/README.md)

* [search](docs/sdks/addresses/README.md#search) - Search addresses via Loqate Capture
* [retrieve](docs/sdks/addresses/README.md#retrieve) - Retrieve full address via Loqate Capture

### [Devices](docs/sdks/devices/README.md)

* [add](docs/sdks/devices/README.md#add) - Generate connect token
* [connect](docs/sdks/devices/README.md#connect) - Complete the device-onboarding handshake
* [refresh](docs/sdks/devices/README.md#refresh) - Renew a device session
* [validate](docs/sdks/devices/README.md#validate) - Validate end-user session

### [Instances](docs/sdks/instances/README.md)

* [handoffToken](docs/sdks/instances/README.md#handofftoken) - Mint a fresh position-scoped handoff token
* [delete](docs/sdks/instances/README.md#delete) - Delete journey state

### [Interaction](docs/sdks/interaction/README.md)

* [postJourneyInteractionLocale](docs/sdks/interaction/README.md#postjourneyinteractionlocale) - Store the language the person picked

### [Interactions](docs/sdks/interactions/README.md)

* [fetch](docs/sdks/interactions/README.md#fetch) - Fetch current interaction
* [submit](docs/sdks/interactions/README.md#submit) - Submit interaction data
* [uploadAsset](docs/sdks/interactions/README.md#uploadasset) - Stream an interaction asset to storage

### [Journeys](docs/sdks/journeys/README.md)

* [start](docs/sdks/journeys/README.md#start) - Start a new journey
* [getState](docs/sdks/journeys/README.md#getstate) - Fetch journey state
* [getSchemas](docs/sdks/journeys/README.md#getschemas) - Fetch interaction JSON schemas
* [terminate](docs/sdks/journeys/README.md#terminate) - Terminate journey

### [~~Tasks~~](docs/sdks/tasks/README.md)

* [~~getSchema~~](docs/sdks/tasks/README.md#getschema) - Fetch V1-compat task schema :warning: **Deprecated**

### [TestScenarios](docs/sdks/testscenarios/README.md)

* [create](docs/sdks/testscenarios/README.md#create) - Create a test scenario on a journey
* [list](docs/sdks/testscenarios/README.md#list) - List a journey's test scenarios
* [get](docs/sdks/testscenarios/README.md#get) - Read a test scenario
* [put](docs/sdks/testscenarios/README.md#put) - Replace a test scenario
* [delete](docs/sdks/testscenarios/README.md#delete) - Delete a test scenario

### [Tokens](docs/sdks/tokens/README.md)

* [generate](docs/sdks/tokens/README.md#generate) - Generate access token

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Standalone functions [standalone-funcs] -->
## Standalone functions

All the methods listed above are available as standalone functions. These
functions are ideal for use in applications running in the browser, serverless
runtimes or other environments where application bundle size is a primary
concern. When using a bundler to build your application, all unused
functionality will be either excluded from the final bundle or tree-shaken away.

To read more about standalone functions, check [FUNCTIONS.md](./FUNCTIONS.md).

<details>

<summary>Available standalone functions</summary>

- [`addressesRetrieve`](docs/sdks/addresses/README.md#retrieve) - Retrieve full address via Loqate Capture
- [`addressesSearch`](docs/sdks/addresses/README.md#search) - Search addresses via Loqate Capture
- [`devicesAdd`](docs/sdks/devices/README.md#add) - Generate connect token
- [`devicesConnect`](docs/sdks/devices/README.md#connect) - Complete the device-onboarding handshake
- [`devicesRefresh`](docs/sdks/devices/README.md#refresh) - Renew a device session
- [`devicesValidate`](docs/sdks/devices/README.md#validate) - Validate end-user session
- [`instancesDelete`](docs/sdks/instances/README.md#delete) - Delete journey state
- [`instancesHandoffToken`](docs/sdks/instances/README.md#handofftoken) - Mint a fresh position-scoped handoff token
- [`interactionPostJourneyInteractionLocale`](docs/sdks/interaction/README.md#postjourneyinteractionlocale) - Store the language the person picked
- [`interactionsFetch`](docs/sdks/interactions/README.md#fetch) - Fetch current interaction
- [`interactionsSubmit`](docs/sdks/interactions/README.md#submit) - Submit interaction data
- [`interactionsUploadAsset`](docs/sdks/interactions/README.md#uploadasset) - Stream an interaction asset to storage
- [`journeysGetSchemas`](docs/sdks/journeys/README.md#getschemas) - Fetch interaction JSON schemas
- [`journeysGetState`](docs/sdks/journeys/README.md#getstate) - Fetch journey state
- [`journeysStart`](docs/sdks/journeys/README.md#start) - Start a new journey
- [`journeysTerminate`](docs/sdks/journeys/README.md#terminate) - Terminate journey
- [`testScenariosCreate`](docs/sdks/testscenarios/README.md#create) - Create a test scenario on a journey
- [`testScenariosDelete`](docs/sdks/testscenarios/README.md#delete) - Delete a test scenario
- [`testScenariosGet`](docs/sdks/testscenarios/README.md#get) - Read a test scenario
- [`testScenariosList`](docs/sdks/testscenarios/README.md#list) - List a journey's test scenarios
- [`testScenariosPut`](docs/sdks/testscenarios/README.md#put) - Replace a test scenario
- [`tokensGenerate`](docs/sdks/tokens/README.md#generate) - Generate access token
- ~~[`tasksGetSchema`](docs/sdks/tasks/README.md#getschema)~~ - Fetch V1-compat task schema :warning: **Deprecated**

</details>
<!-- End Standalone functions [standalone-funcs] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries.  If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API.  However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a retryConfig object to the call:
```typescript
import { Go } from "@gbg/go-core";

const go = new Go({
  customerAccess: process.env["GO_CUSTOMER_ACCESS"] ?? "",
});

async function run() {
  const result = await go.journeys.start({
    xGbgScenario: "my-scenario",
  }, {
    retries: {
      strategy: "backoff",
      backoff: {
        initialInterval: 1,
        maxInterval: 50,
        exponent: 1.1,
        maxElapsedTime: 100,
      },
      retryConnectionErrors: false,
    },
  });

  console.log(result);
}

run();

```

If you'd like to override the default retry strategy for all operations that support retries, you can provide a retryConfig at SDK initialization:
```typescript
import { Go } from "@gbg/go-core";

const go = new Go({
  retryConfig: {
    strategy: "backoff",
    backoff: {
      initialInterval: 1,
      maxInterval: 50,
      exponent: 1.1,
      maxElapsedTime: 100,
    },
    retryConnectionErrors: false,
  },
  customerAccess: process.env["GO_CUSTOMER_ACCESS"] ?? "",
});

async function run() {
  const result = await go.journeys.start({
    xGbgScenario: "my-scenario",
  });

  console.log(result);
}

run();

```
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

[`GoError`](./src/models/errors/go-error.ts) is the base class for all HTTP error responses. It has the following properties:

| Property            | Type       | Description                                                                             |
| ------------------- | ---------- | --------------------------------------------------------------------------------------- |
| `error.message`     | `string`   | Error message                                                                           |
| `error.statusCode`  | `number`   | HTTP response status code eg `404`                                                      |
| `error.headers`     | `Headers`  | HTTP response headers                                                                   |
| `error.body`        | `string`   | HTTP body. Can be empty string if no body is returned.                                  |
| `error.rawResponse` | `Response` | Raw HTTP response                                                                       |
| `error.data$`       |            | Optional. Some errors may contain structured data. [See Error Classes](#error-classes). |

### Example
```typescript
import { Go } from "@gbg/go-core";
import * as errors from "@gbg/go-core/models/errors";

const go = new Go({
  customerAccess: process.env["GO_CUSTOMER_ACCESS"] ?? "",
});

async function run() {
  try {
    const result = await go.journeys.start({
      xGbgScenario: "my-scenario",
    });

    console.log(result);
  } catch (error) {
    // The base class for HTTP error responses
    if (error instanceof errors.GoError) {
      console.log(error.message);
      console.log(error.statusCode);
      console.log(error.body);
      console.log(error.headers);

      // Depending on the method different errors may be thrown
      if (error instanceof errors.ErrorResponse) {
        console.log(error.data$.errors); // GbgError[]
      }
    }
  }
}

run();

```

### Error Classes
**Primary errors:**
* [`GoError`](./src/models/errors/go-error.ts): The base class for HTTP error responses.
  * [`ErrorResponse`](./src/models/errors/error-response.ts): *

<details><summary>Less common errors (7)</summary>

<br />

**Network errors:**
* [`ConnectionError`](./src/models/errors/http-client-errors.ts): HTTP client was unable to make a request to a server.
* [`RequestTimeoutError`](./src/models/errors/http-client-errors.ts): HTTP request timed out due to an AbortSignal signal.
* [`RequestAbortedError`](./src/models/errors/http-client-errors.ts): HTTP request was aborted by the client.
* [`InvalidRequestError`](./src/models/errors/http-client-errors.ts): Any input used to create a request is invalid.
* [`UnexpectedClientError`](./src/models/errors/http-client-errors.ts): Unrecognised or unexpected error.


**Inherit from [`GoError`](./src/models/errors/go-error.ts)**:
* [`OAuthErrorResponse`](./src/models/errors/o-auth-error-response.ts): Invalid request. Check your credentials. Applicable to 1 of 23 methods.*
* [`ResponseValidationError`](./src/models/errors/response-validation-error.ts): Type mismatch between the data returned from the server and the structure expected by the SDK. See `error.rawValue` for the raw value and `error.pretty()` for a nicely formatted multi-line string.

</details>

\* Check [the method documentation](#available-resources-and-operations) to see if the error is applicable.
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Select Server by Index

You can override the default server globally by passing a server index to the `serverIdx: number` optional parameter when initializing the SDK client instance. The selected server will then be used as the default on the operations that use it. This table lists the indexes associated with the available servers:

| #   | Server                                         | Description |
| --- | ---------------------------------------------- | ----------- |
| 0   | `https://eu.platform.go.gbgplc.com/v2/captain` | EU          |
| 1   | `https://us.platform.go.gbgplc.com/v2/captain` | US          |
| 2   | `https://au.platform.go.gbgplc.com/v2/captain` | AU          |

#### Example

```typescript
import { Go } from "@gbg/go-core";

const go = new Go({
  serverIdx: 0,
  customerAccess: process.env["GO_CUSTOMER_ACCESS"] ?? "",
});

async function run() {
  const result = await go.journeys.start({
    xGbgScenario: "my-scenario",
  });

  console.log(result);
}

run();

```

### Override Server URL Per-Client

The default server can also be overridden globally by passing a URL to the `serverURL: string` optional parameter when initializing the SDK client instance. For example:
```typescript
import { Go } from "@gbg/go-core";

const go = new Go({
  serverURL: "https://au.platform.go.gbgplc.com/v2/captain",
  customerAccess: process.env["GO_CUSTOMER_ACCESS"] ?? "",
});

async function run() {
  const result = await go.journeys.start({
    xGbgScenario: "my-scenario",
  });

  console.log(result);
}

run();

```

### Override Server URL Per-Operation

The server URL can also be overridden on a per-operation basis, provided a server list was specified for the operation. For example:
```typescript
import { Go } from "@gbg/go-core";

const go = new Go();

async function run() {
  const result = await go.tokens.generate(undefined, {
    serverURL: "https://api.auth.gbgplc.com",
  });

  console.log(result);
}

run();

```
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The TypeScript SDK makes API calls using an `HTTPClient` that wraps the native
[Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API). This
client is a thin wrapper around `fetch` and provides the ability to attach hooks
around the request lifecycle that can be used to modify the request or handle
errors and response.

The `HTTPClient` constructor takes an optional `fetcher` argument that can be
used to integrate a third-party HTTP client or when writing tests to mock out
the HTTP client and feed in fixtures.

The following example shows how to:
- route requests through a proxy server using [undici](https://www.npmjs.com/package/undici)'s ProxyAgent
- use the `"beforeRequest"` hook to add a custom header and a timeout to requests
- use the `"requestError"` hook to log errors

```typescript
import { Go } from "@gbg/go-core";
import { ProxyAgent } from "undici";
import { HTTPClient } from "@gbg/go-core/lib/http";

const dispatcher = new ProxyAgent("http://proxy.example.com:8080");

const httpClient = new HTTPClient({
  // 'fetcher' takes a function that has the same signature as native 'fetch'.
  fetcher: (input, init) =>
    // 'dispatcher' is specific to undici and not part of the standard Fetch API.
    fetch(input, { ...init, dispatcher } as RequestInit),
});

httpClient.addHook("beforeRequest", (request) => {
  const nextRequest = new Request(request, {
    signal: request.signal || AbortSignal.timeout(5000)
  });

  nextRequest.headers.set("x-custom-header", "custom value");

  return nextRequest;
});

httpClient.addHook("requestError", (error, request) => {
  console.group("Request Error");
  console.log("Reason:", `${error}`);
  console.log("Endpoint:", `${request.method} ${request.url}`);
  console.groupEnd();
});

const sdk = new Go({ httpClient: httpClient });
```
<!-- End Custom HTTP Client [http-client] -->

## Analytics

The SDK sends an `X-GBG-Source` request header identifying the SDK and its
version (the same value as the user agent). GBG uses it for anonymous usage
analytics. It carries no personal or request data.

## Authenticating interaction calls

Most operations take the client-level token you pass as `customerAccess`.

`interactions.fetch` and `interactions.submit` are different. They accept either
a customer token or an end-user interaction token, so they take their own
security argument, and **the client-level token is not used for them**. If you
do not pass one, the request goes out with no `Authorization` header and nothing
warns you.

```typescript
const sdk = new Go({ customerAccess: customerToken });

// journeys.* use the client-level token
await sdk.journeys.start({ resourceId, context });

// interactions.* need the token per call
await sdk.interactions.fetch(
  { interactionAccess: endUserToken },
  { body: { instanceId } },
);
```

Set `interactionAccess` for an end-user token or `customerAccess` for a customer
token, not both. The per-call argument takes a token string only: unlike the
client-level option it does not accept a function, so if you refresh tokens you
need to resolve one before each call.

## Error handling notes

Two things about the generated error types are easy to get wrong.

**Check `ResponseValidationError` before `SDKValidationError`.** For backwards
compatibility `SDKValidationError` matches by shape rather than by class, so
`responseValidationError instanceof SDKValidationError` is also `true`. Order
your checks accordingly.

```typescript
if (err instanceof ResponseValidationError) {
  // the server replied, but the body did not match the schema
} else if (err instanceof SDKValidationError) {
  // input validation failed before the request went out
}
```

**Not every API error is an `ErrorResponse`.** Only the statuses declared in the
spec for a given operation are typed. Token failures arrive as
`OAuthErrorResponse`, with the OAuth `error` and `error_description`. Undeclared
statuses (today: 422 on submit) arrive as `GoDefaultError`. Handle all three.

## Debug logging and sensitive data

The debug logger prints every request header, including the full
`Authorization: Bearer …` value, and complete request and response bodies. The
token response carries the access token, and `interactions.submit` carries
base64-encoded document and selfie images. Unlike the Java SDK, nothing is
redacted.

It is off unless you pass `debugLogger` or set `GO_DEBUG`. Keep it off in
production, and do not send debug output to a shared log sink. If you need it,
pass a logger that masks bearer tokens before they are written:

```typescript
const mask = (a: unknown) =>
  typeof a === "string" ? a.replace(/Bearer\s+\S+/gi, "Bearer [redacted]") : a;

const sdk = new Go({
  debugLogger: {
    group: (...a: unknown[]) => console.group(...a.map(mask)),
    groupEnd: () => console.groupEnd(),
    log: (...a: unknown[]) => console.log(...a.map(mask)),
  },
});
```

This masks headers only. Bodies are logged as objects, so leave the logger off
for calls that carry tokens or images.

<!-- Start Debugging [debug] -->
## Debugging

You can setup your SDK to emit debug logs for SDK requests and responses.

You can pass a logger that matches `console`'s interface as an SDK option.

> [!WARNING]
> Beware that debug logging will reveal secrets, like API tokens in headers, in log messages printed to a console or files. It's recommended to use this feature only during local development and not in production.

```typescript
import { Go } from "@gbg/go-core";

const sdk = new Go({ debugLogger: console });
```

You can also enable a default debug logger by setting an environment variable `GO_DEBUG` to `true`, `1`, `yes` or `on` (case-insensitive). Any other value leaves it off.
<!-- End Debugging [debug] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->

# Development

## Maturity

This SDK is in beta, and there may be breaking changes between versions without a major version update. Therefore, we recommend pinning usage
to a specific package version. This way, you can install the same version each time without breaking changes unless you are intentionally
looking for the latest version.

## Contributions

While we value open-source contributions to this SDK, this library is generated programmatically. Any manual changes added to internal files will be overwritten on the next generation.
We look forward to hearing your feedback. Feel free to open a PR or an issue with a proof of concept and we'll do our best to include it in a future release.

### SDK Created by [Speakeasy](https://www.speakeasy.com/?utm_source=@gbg/go-core&utm_campaign=typescript)
