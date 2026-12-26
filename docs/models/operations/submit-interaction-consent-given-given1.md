# SubmitInteractionConsentGivenGiven1

## Example Usage

```typescript
import { SubmitInteractionConsentGivenGiven1 } from "@gbg/go-core/models/operations";

let value: SubmitInteractionConsentGivenGiven1 = {
  decision: "given",
  renderToken: "<value>",
  language: "<value>",
  checked: {},
};
```

## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `decision`                                                                                     | [operations.SubmitInteractionDecision](../../models/operations/submit-interaction-decision.md) | :heavy_check_mark:                                                                             | N/A                                                                                            |
| `renderToken`                                                                                  | *string*                                                                                       | :heavy_check_mark:                                                                             | N/A                                                                                            |
| `language`                                                                                     | *string*                                                                                       | :heavy_check_mark:                                                                             | N/A                                                                                            |
| `checked`                                                                                      | [operations.SubmitInteractionChecked](../../models/operations/submit-interaction-checked.md)   | :heavy_check_mark:                                                                             | N/A                                                                                            |