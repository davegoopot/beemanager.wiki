# Beehive manager technical architecture

## System context diagram

```mermaid
C4Context
    title System context diagram
    Person(beekeeper, "Beekeeper")
    System(beemanager, "Bee hive management", "Allows beekeepers to track the progress of their hives.")
    Rel(beekeeper, beemanager, "Uses")
```

## Container diagram: Bee hive management

```mermaid
C4Container
    title Container diagram: Bee hive management

    Person(beekeeper, "Beekeeper")

    Container_Boundary(c1, "Bee hive management") {
        Container(homepage, "Home page", "Razor Page")
    }

    Rel(beekeeper, homepage, "Uses", "HTTPS")
```