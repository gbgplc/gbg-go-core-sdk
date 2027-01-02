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
  at: new Date("2027-01-20T13:13:52.467Z"),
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
  at: new Date("2025-04-10T05:28:40.413Z"),
};
```

