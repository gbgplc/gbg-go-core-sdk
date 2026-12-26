# StartJourneyConsentGivenUnion


## Supported Types

### `operations.StartJourneyConsentGivenGiven1`

```typescript
const value: operations.StartJourneyConsentGivenGiven1 = {
  decision: "given",
  renderToken: "<value>",
  language: "<value>",
  checked: {},
};
```

### `operations.StartJourneyConsentGivenAttested1`

```typescript
const value: operations.StartJourneyConsentGivenAttested1 = {
  status: "attested",
};
```

### `operations.StartJourneyConsentGivenGiven2`

```typescript
const value: operations.StartJourneyConsentGivenGiven2 = {
  status: "given",
  consentEventId: "<id>",
  at: new Date("2025-11-29T17:00:42.894Z"),
  language: "<value>",
  parties: [],
};
```

### `operations.StartJourneyConsentGivenAttested2`

```typescript
const value: operations.StartJourneyConsentGivenAttested2 = {
  status: "attested",
  basis: "request",
  consentEventId: "<id>",
  at: new Date("2024-02-21T09:30:55.368Z"),
};
```

