# StartJourneyConsentGivenUnion


## Supported Types

### [`StartJourneyConsentGivenGiven1`](../../models/operations/StartJourneyConsentGivenGiven1.md)

```java
StartJourneyConsentGivenUnion value = StartJourneyConsentGivenUnion.of(StartJourneyConsentGivenGiven1.builder()
    .decision(StartJourneyDecision.GIVEN)
    .renderToken("<value>")
    .language("<value>")
    .checked(StartJourneyChecked.builder()
        .build())
    .build());
```

**Referred Types:** [StartJourneyDecision](../../models/operations/StartJourneyDecision.md), [StartJourneyChecked](../../models/operations/StartJourneyChecked.md)

### [`StartJourneyConsentGivenAttested1`](../../models/operations/StartJourneyConsentGivenAttested1.md)

```java
StartJourneyConsentGivenUnion value = StartJourneyConsentGivenUnion.of(StartJourneyConsentGivenAttested1.builder()
    .status(StartJourneyStatusAttested1.ATTESTED)
    .build());
```

**Referred Types:** [StartJourneyStatusAttested1](../../models/operations/StartJourneyStatusAttested1.md)

### [`StartJourneyConsentGivenGiven2`](../../models/operations/StartJourneyConsentGivenGiven2.md)

```java
StartJourneyConsentGivenUnion value = StartJourneyConsentGivenUnion.of(StartJourneyConsentGivenGiven2.builder()
    .status(StartJourneyStatusGiven.GIVEN)
    .consentEventId("<id>")
    .at(OffsetDateTime.parse("2025-11-29T17:00:42.894Z"))
    .language("<value>")
    .parties(List.of())
    .build());
```

**Referred Types:** [StartJourneyStatusGiven](../../models/operations/StartJourneyStatusGiven.md)

### [`StartJourneyConsentGivenAttested2`](../../models/operations/StartJourneyConsentGivenAttested2.md)

```java
StartJourneyConsentGivenUnion value = StartJourneyConsentGivenUnion.of(StartJourneyConsentGivenAttested2.builder()
    .status(StartJourneyStatusAttested2.ATTESTED)
    .basis(StartJourneyBasis.REQUEST)
    .consentEventId("<id>")
    .at(OffsetDateTime.parse("2024-02-21T09:30:55.368Z"))
    .build());
```

**Referred Types:** [StartJourneyStatusAttested2](../../models/operations/StartJourneyStatusAttested2.md), [StartJourneyBasis](../../models/operations/StartJourneyBasis.md)

## Consumption Patterns

### Java 11+ (Accessor Methods)

```java
if (value.startJourneyConsentGivenGiven1().isPresent()) {
    com.gbg.gocore.models.operations.StartJourneyConsentGivenGiven1 startJourneyConsentGivenGiven1Value = value.startJourneyConsentGivenGiven1().get();
    // Handle startJourneyConsentGivenGiven1 variant
} else if (value.startJourneyConsentGivenAttested1().isPresent()) {
    com.gbg.gocore.models.operations.StartJourneyConsentGivenAttested1 startJourneyConsentGivenAttested1Value = value.startJourneyConsentGivenAttested1().get();
    // Handle startJourneyConsentGivenAttested1 variant
} else if (value.startJourneyConsentGivenGiven2().isPresent()) {
    com.gbg.gocore.models.operations.StartJourneyConsentGivenGiven2 startJourneyConsentGivenGiven2Value = value.startJourneyConsentGivenGiven2().get();
    // Handle startJourneyConsentGivenGiven2 variant
} else if (value.startJourneyConsentGivenAttested2().isPresent()) {
    com.gbg.gocore.models.operations.StartJourneyConsentGivenAttested2 startJourneyConsentGivenAttested2Value = value.startJourneyConsentGivenAttested2().get();
    // Handle startJourneyConsentGivenAttested2 variant
} else if (value.asJson().isPresent()) {
    com.fasterxml.jackson.databind.JsonNode raw = value.asJson().get();
    // Handle unknown variant fallback
}
```
