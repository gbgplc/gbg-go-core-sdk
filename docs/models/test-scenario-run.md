# TestScenarioRun

## Example Usage

```typescript
import { TestScenarioRun } from "@gbg/go-core/models";

let value: TestScenarioRun = {
  name: "pass",
  tier: "org",
  version: "5vmrff11",
  source: "frozen",
};
```

## Fields

| Field                                                       | Type                                                        | Required                                                    | Description                                                 | Example                                                     |
| ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| `name`                                                      | *string*                                                    | :heavy_check_mark:                                          | The scenario name, or "inline".                             | pass                                                        |
| `tier`                                                      | *string*                                                    | :heavy_minus_sign:                                          | "org" or "platform".                                        | org                                                         |
| `version`                                                   | *string*                                                    | :heavy_minus_sign:                                          | The scenario revision that ran.                             | 5vmrff11                                                    |
| `source`                                                    | *string*                                                    | :heavy_minus_sign:                                          | "frozen" (published with the Production version) or "live". | frozen                                                      |