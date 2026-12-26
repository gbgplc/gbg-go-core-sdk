# SubmitInteractionConsentGivenAttested2

## Example Usage

```typescript
import { SubmitInteractionConsentGivenAttested2 } from "@gbg/go-core/models/operations";

let value: SubmitInteractionConsentGivenAttested2 = {
  status: "attested",
  basis: "agreement",
  consentEventId: "<id>",
  at: new Date("2024-04-09T07:39:09.930Z"),
};
```

## Fields

| Field                                                                                                         | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `status`                                                                                                      | [operations.SubmitInteractionStatusAttested2](../../models/operations/submit-interaction-status-attested2.md) | :heavy_check_mark:                                                                                            | N/A                                                                                                           |
| `basis`                                                                                                       | [operations.SubmitInteractionBasis](../../models/operations/submit-interaction-basis.md)                      | :heavy_check_mark:                                                                                            | N/A                                                                                                           |
| `consentEventId`                                                                                              | *string*                                                                                                      | :heavy_check_mark:                                                                                            | N/A                                                                                                           |
| `at`                                                                                                          | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                 | :heavy_check_mark:                                                                                            | N/A                                                                                                           |
| `jurisdiction`                                                                                                | *string*                                                                                                      | :heavy_minus_sign:                                                                                            | N/A                                                                                                           |