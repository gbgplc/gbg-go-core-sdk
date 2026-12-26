# SubmitInteractionConsentGivenGiven2

## Example Usage

```typescript
import { SubmitInteractionConsentGivenGiven2 } from "@gbg/go-core/models/operations";

let value: SubmitInteractionConsentGivenGiven2 = {
  status: "given",
  consentEventId: "<id>",
  at: new Date("2026-01-20T05:39:35.145Z"),
  language: "<value>",
  parties: [],
};
```

## Fields

| Field                                                                                                         | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `status`                                                                                                      | [operations.SubmitInteractionStatusGiven](../../models/operations/submit-interaction-status-given.md)         | :heavy_check_mark:                                                                                            | N/A                                                                                                           |
| `consentEventId`                                                                                              | *string*                                                                                                      | :heavy_check_mark:                                                                                            | N/A                                                                                                           |
| `at`                                                                                                          | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                 | :heavy_check_mark:                                                                                            | N/A                                                                                                           |
| `jurisdiction`                                                                                                | *string*                                                                                                      | :heavy_minus_sign:                                                                                            | N/A                                                                                                           |
| `language`                                                                                                    | *string*                                                                                                      | :heavy_check_mark:                                                                                            | N/A                                                                                                           |
| `parties`                                                                                                     | [operations.SubmitInteractionParty](../../models/operations/submit-interaction-party.md)[]                    | :heavy_check_mark:                                                                                            | N/A                                                                                                           |
| `linkedDocuments`                                                                                             | [operations.SubmitInteractionLinkedDocument](../../models/operations/submit-interaction-linked-document.md)[] | :heavy_minus_sign:                                                                                            | N/A                                                                                                           |