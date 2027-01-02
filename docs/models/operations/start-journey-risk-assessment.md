# StartJourneyRiskAssessment

## Example Usage

```typescript
import { StartJourneyRiskAssessment } from "@gbg/go-core/models/operations";

let value: StartJourneyRiskAssessment = {
  type: "customer",
};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `level`                                                                                           | [operations.StartJourneyLevel](../../models/operations/start-journey-level.md)                    | :heavy_minus_sign:                                                                                | The risk level the assessment assigned: high, medium or low; error if it could not assign one.    |
| `outcome`                                                                                         | [operations.StartJourneyOutcome](../../models/operations/start-journey-outcome.md)                | :heavy_minus_sign:                                                                                | The outcome the assessment reached: pass, fail or defer; error if it could not reach one.         |
| `flag`                                                                                            | *boolean*                                                                                         | :heavy_minus_sign:                                                                                | Whether the assessment flagged the subject. Absent if the assessment reported no flag.            |
| `score`                                                                                           | *number*                                                                                          | :heavy_minus_sign:                                                                                | The risk score the assessment assigned, an integer from 1 to 1000.                                |
| `type`                                                                                            | [operations.StartJourneyTypeCustomer](../../models/operations/start-journey-type-customer.md)     | :heavy_check_mark:                                                                                | The kind of risk assessment. "customer" is the assessment the customer supplied for this subject. |