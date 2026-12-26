# SubmitInteractionConsentGivenUnion


## Supported Types

### [`SubmitInteractionConsentGivenGiven1`](../../models/operations/SubmitInteractionConsentGivenGiven1.md)

```java
SubmitInteractionConsentGivenUnion value = SubmitInteractionConsentGivenUnion.of(SubmitInteractionConsentGivenGiven1.builder()
    .decision(SubmitInteractionDecision.GIVEN)
    .renderToken("<value>")
    .language("<value>")
    .checked(SubmitInteractionChecked.builder()
        .build())
    .build());
```

**Referred Types:** [SubmitInteractionDecision](../../models/operations/SubmitInteractionDecision.md), [SubmitInteractionChecked](../../models/operations/SubmitInteractionChecked.md)

### [`SubmitInteractionConsentGivenAttested1`](../../models/operations/SubmitInteractionConsentGivenAttested1.md)

```java
SubmitInteractionConsentGivenUnion value = SubmitInteractionConsentGivenUnion.of(SubmitInteractionConsentGivenAttested1.builder()
    .status(SubmitInteractionStatusAttested1.ATTESTED)
    .build());
```

**Referred Types:** [SubmitInteractionStatusAttested1](../../models/operations/SubmitInteractionStatusAttested1.md)

### [`SubmitInteractionConsentGivenGiven2`](../../models/operations/SubmitInteractionConsentGivenGiven2.md)

```java
SubmitInteractionConsentGivenUnion value = SubmitInteractionConsentGivenUnion.of(SubmitInteractionConsentGivenGiven2.builder()
    .status(SubmitInteractionStatusGiven.GIVEN)
    .consentEventId("<id>")
    .at(OffsetDateTime.parse("2026-01-20T05:39:35.145Z"))
    .language("<value>")
    .parties(List.of())
    .build());
```

**Referred Types:** [SubmitInteractionStatusGiven](../../models/operations/SubmitInteractionStatusGiven.md)

### [`SubmitInteractionConsentGivenAttested2`](../../models/operations/SubmitInteractionConsentGivenAttested2.md)

```java
SubmitInteractionConsentGivenUnion value = SubmitInteractionConsentGivenUnion.of(SubmitInteractionConsentGivenAttested2.builder()
    .status(SubmitInteractionStatusAttested2.ATTESTED)
    .basis(SubmitInteractionBasis.AGREEMENT)
    .consentEventId("<id>")
    .at(OffsetDateTime.parse("2024-04-09T07:39:09.930Z"))
    .build());
```

**Referred Types:** [SubmitInteractionStatusAttested2](../../models/operations/SubmitInteractionStatusAttested2.md), [SubmitInteractionBasis](../../models/operations/SubmitInteractionBasis.md)

## Consumption Patterns

### Java 11+ (Accessor Methods)

```java
if (value.submitInteractionConsentGivenGiven1().isPresent()) {
    com.gbg.gocore.models.operations.SubmitInteractionConsentGivenGiven1 submitInteractionConsentGivenGiven1Value = value.submitInteractionConsentGivenGiven1().get();
    // Handle submitInteractionConsentGivenGiven1 variant
} else if (value.submitInteractionConsentGivenAttested1().isPresent()) {
    com.gbg.gocore.models.operations.SubmitInteractionConsentGivenAttested1 submitInteractionConsentGivenAttested1Value = value.submitInteractionConsentGivenAttested1().get();
    // Handle submitInteractionConsentGivenAttested1 variant
} else if (value.submitInteractionConsentGivenGiven2().isPresent()) {
    com.gbg.gocore.models.operations.SubmitInteractionConsentGivenGiven2 submitInteractionConsentGivenGiven2Value = value.submitInteractionConsentGivenGiven2().get();
    // Handle submitInteractionConsentGivenGiven2 variant
} else if (value.submitInteractionConsentGivenAttested2().isPresent()) {
    com.gbg.gocore.models.operations.SubmitInteractionConsentGivenAttested2 submitInteractionConsentGivenAttested2Value = value.submitInteractionConsentGivenAttested2().get();
    // Handle submitInteractionConsentGivenAttested2 variant
} else if (value.asJson().isPresent()) {
    com.fasterxml.jackson.databind.JsonNode raw = value.asJson().get();
    // Handle unknown variant fallback
}
```
