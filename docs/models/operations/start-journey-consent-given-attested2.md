# StartJourneyConsentGivenAttested2

## Example Usage

```typescript
import { StartJourneyConsentGivenAttested2 } from "@gbg/go-core/models/operations";

let value: StartJourneyConsentGivenAttested2 = {
  status: "attested",
  basis: "request",
  consentEventId: "<id>",
  at: new Date("2024-02-21T09:30:55.368Z"),
};
```

## Fields

| Field                                                                                               | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `status`                                                                                            | [operations.StartJourneyStatusAttested2](../../models/operations/start-journey-status-attested2.md) | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `basis`                                                                                             | [operations.StartJourneyBasis](../../models/operations/start-journey-basis.md)                      | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `consentEventId`                                                                                    | *string*                                                                                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `at`                                                                                                | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)       | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `jurisdiction`                                                                                      | *string*                                                                                            | :heavy_minus_sign:                                                                                  | N/A                                                                                                 |