# SubmitInteractionConsentGivenUnion


## Supported Types

### `operations.SubmitInteractionConsentGivenGiven1`

```typescript
const value: operations.SubmitInteractionConsentGivenGiven1 = {
  decision: "given",
  renderToken: "<value>",
  language: "<value>",
  checked: {},
};
```

### `operations.SubmitInteractionConsentGivenAttested1`

```typescript
const value: operations.SubmitInteractionConsentGivenAttested1 = {
  status: "attested",
};
```

### `operations.SubmitInteractionConsentGivenGiven2`

```typescript
const value: operations.SubmitInteractionConsentGivenGiven2 = {
  status: "given",
  consentEventId: "<id>",
  at: new Date("2026-01-20T05:39:35.145Z"),
  language: "<value>",
  parties: [],
};
```

### `operations.SubmitInteractionConsentGivenAttested2`

```typescript
const value: operations.SubmitInteractionConsentGivenAttested2 = {
  status: "attested",
  basis: "agreement",
  consentEventId: "<id>",
  at: new Date("2024-04-09T07:39:09.930Z"),
};
```

