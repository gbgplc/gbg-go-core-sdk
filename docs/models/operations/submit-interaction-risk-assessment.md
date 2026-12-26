# SubmitInteractionRiskAssessment

## Example Usage

```typescript
import { SubmitInteractionRiskAssessment } from "@gbg/go-core/models/operations";

let value: SubmitInteractionRiskAssessment = {
  type: "customer",
};
```

## Fields

| Field                                                                                                   | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `level`                                                                                                 | [operations.SubmitInteractionLevel](../../models/operations/submit-interaction-level.md)                | :heavy_minus_sign:                                                                                      | The risk level the assessment assigned: high, medium or low; error if it could not assign one.          |
| `outcome`                                                                                               | [operations.SubmitInteractionOutcome](../../models/operations/submit-interaction-outcome.md)            | :heavy_minus_sign:                                                                                      | The outcome the assessment reached: pass, fail or defer; error if it could not reach one.               |
| `flag`                                                                                                  | *boolean*                                                                                               | :heavy_minus_sign:                                                                                      | Whether the assessment flagged the subject. Absent if the assessment reported no flag.                  |
| `score`                                                                                                 | *number*                                                                                                | :heavy_minus_sign:                                                                                      | The risk score the assessment assigned, an integer from 1 to 1000.                                      |
| `type`                                                                                                  | [operations.SubmitInteractionTypeCustomer](../../models/operations/submit-interaction-type-customer.md) | :heavy_check_mark:                                                                                      | The kind of risk assessment. "customer" is the assessment the customer supplied for this subject.       |