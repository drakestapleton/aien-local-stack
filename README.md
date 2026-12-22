> **RETIRED:** This repository is retired and preserved read-only as historical archive. Active development has moved to the **omega-mv** monorepo ([Interplane](https://interplane.io/drakestapleton/omega-mv) | [GitHub](https://github.com/drakestapleton/omega-mv)).

# aien-local-stack

In-process composition stack integrating AEGIS and Sovereign Core via AIEN protocols.

## Architectural Mandate

```text
            aien-local-stack
             /           \
            ▼             ▼
      aegis-runtime   sovereign-core
            \             /
             \           /
              protocols
```

`aien-local-stack` composes the autonomous agent plane (`aegis-runtime`) and the accelerated inference engine (`aien-sovereign-core`) inside a single process without allowing either subsystem to directly import the other.
