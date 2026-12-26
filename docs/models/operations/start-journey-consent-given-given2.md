# StartJourneyConsentGivenGiven2

## Example Usage

```typescript
import { StartJourneyConsentGivenGiven2 } from "@gbg/go-core/models/operations";

let value: StartJourneyConsentGivenGiven2 = {
  status: "given",
  consentEventId: "<id>",
  at: new Date("2025-11-29T17:00:42.894Z"),
  language: "<value>",
  parties: [],
};
```

## Fields

| Field                                                                                               | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `status`                                                                                            | [operations.StartJourneyStatusGiven](../../models/operations/start-journey-status-given.md)         | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `consentEventId`                                                                                    | *string*                                                                                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `at`                                                                                                | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)       | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `jurisdiction`                                                                                      | *string*                                                                                            | :heavy_minus_sign:                                                                                  | N/A                                                                                                 |
| `language`                                                                                          | *string*                                                                                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `parties`                                                                                           | [operations.StartJourneyParty](../../models/operations/start-journey-party.md)[]                    | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `linkedDocuments`                                                                                   | [operations.StartJourneyLinkedDocument](../../models/operations/start-journey-linked-document.md)[] | :heavy_minus_sign:                                                                                  | N/A                                                                                                 |