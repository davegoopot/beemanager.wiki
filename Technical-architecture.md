# Beehive manager technical architecture

## System context diagram

```mermaid
C4Context
    title System context diagram
    Person(beekeeper, "Beekeeper")
    System(beemanager, "Bee hive management", "Allows beekeepers to track the progress of their hives.")
    Rel(beekeeper, beemanager, "Uses")
```