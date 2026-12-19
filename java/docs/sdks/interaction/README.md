# Interaction

## Overview

User interaction management (End-User Token required)

### Available Operations

* [postJourneyInteractionLocale](#postjourneyinteractionlocale) - Store the language the person picked

## postJourneyInteractionLocale

Stores the language the person picked in the journey, so the journey keeps showing it when its page is loaded again. Device-token only, and only from the device that started the journey. Returns { stored: true } when the choice is kept, and { stored: false } when nothing is kept for this caller (the feature is off in this environment, the device joined the journey from another device, or the journey can no longer keep data). A language Captain does not offer returns 422.

### Example Usage

<!-- UsageSnippet language="java" operationID="post_/journey/interaction/locale" method="post" path="/journey/interaction/locale" -->
```java
package hello.world;

import com.gbg.gocore.Go;
import com.gbg.gocore.models.errors.ErrorResponse;
import com.gbg.gocore.models.operations.PostJourneyInteractionLocaleRequest;
import com.gbg.gocore.models.operations.PostJourneyInteractionLocaleResponse;
import com.gbg.gocore.models.operations.PostJourneyInteractionLocaleSecurity;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorResponse, Exception {

        Go sdk = Go.builder()
            .build();

        PostJourneyInteractionLocaleRequest req = PostJourneyInteractionLocaleRequest.builder()
                .instanceId("<id>")
                .locale("fr")
                .build();

        PostJourneyInteractionLocaleResponse res = sdk.interaction().postJourneyInteractionLocale()
                .request(req)
                .security(PostJourneyInteractionLocaleSecurity.builder()
                    .interactionAccess(System.getenv().getOrDefault("INTERACTION_ACCESS", ""))
                    .build())
                .call();

        if (res.object().isPresent()) {
            System.out.println(res.object().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                                                | Type                                                                                                                                     | Required                                                                                                                                 | Description                                                                                                                              |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                                                | [PostJourneyInteractionLocaleRequest](../../models/operations/PostJourneyInteractionLocaleRequest.md)                                    | :heavy_check_mark:                                                                                                                       | The request object to use for the request.                                                                                               |
| `security`                                                                                                                               | [com.gbg.gocore.models.operations.PostJourneyInteractionLocaleSecurity](../../models/operations/PostJourneyInteractionLocaleSecurity.md) | :heavy_check_mark:                                                                                                                       | The security requirements to use for the request.                                                                                        |

### Response

**[PostJourneyInteractionLocaleResponse](../../models/operations/PostJourneyInteractionLocaleResponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| models/errors/ErrorResponse       | 400, 401, 403, 404, 409, 422, 429 | application/json                  |
| models/errors/ErrorResponse       | 500, 503                          | application/json                  |
| models/errors/APIException        | 4XX, 5XX                          | \*/\*                             |