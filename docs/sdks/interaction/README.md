# Interaction

## Overview

User interaction management (End-User Token required)

### Available Operations

* [postJourneyInteractionLocale](#postjourneyinteractionlocale) - Store the language the person picked

## postJourneyInteractionLocale

Stores the language the person picked in the journey, so the journey keeps showing it when its page is loaded again. Device-token only, and only from the device that started the journey. Returns { stored: true } when the choice is kept, and { stored: false } when nothing is kept for this caller (the feature is off in this environment, the device joined the journey from another device, or the journey can no longer keep data). A language Captain does not offer returns 422.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/journey/interaction/locale" method="post" path="/journey/interaction/locale" -->
```typescript
import { Go } from "@gbg/go-core";

const go = new Go();

async function run() {
  const result = await go.interaction.postJourneyInteractionLocale({
    interactionAccess: process.env["GO_INTERACTION_ACCESS"] ?? "",
  }, {
    instanceId: "<id>",
    locale: "fr",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { GoCore } from "@gbg/go-core/core.js";
import { interactionPostJourneyInteractionLocale } from "@gbg/go-core/funcs/interaction-post-journey-interaction-locale.js";

// Use `GoCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const go = new GoCore();

async function run() {
  const res = await interactionPostJourneyInteractionLocale(go, {
    interactionAccess: process.env["GO_INTERACTION_ACCESS"] ?? "",
  }, {
    instanceId: "<id>",
    locale: "fr",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("interactionPostJourneyInteractionLocale failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.PostJourneyInteractionLocaleRequest](../../models/operations/post-journey-interaction-locale-request.md)                                                           | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `security`                                                                                                                                                                     | [operations.PostJourneyInteractionLocaleSecurity](../../models/operations/post-journey-interaction-locale-security.md)                                                         | :heavy_check_mark:                                                                                                                                                             | The security requirements to use for the request.                                                                                                                              |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.PostJourneyInteractionLocaleResponse](../../models/operations/post-journey-interaction-locale-response.md)\>**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.ErrorResponse              | 400, 401, 403, 404, 409, 422, 429 | application/json                  |
| errors.ErrorResponse              | 500, 503                          | application/json                  |
| errors.GoDefaultError             | 4XX, 5XX                          | \*/\*                             |