# C4 model

The C4 model shows the architecture as maps at different zoom levels, from the whole system down to
code. These pages are the single source of the diagrams. The [arc42 pages](../02-arc42/README.md)
link here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The system as one box, its users and the external systems | Everyone |
| 2 | [Container](02-container.md) | The runnable parts (static pages, PHP scripts, database, browser storage) | Technical people |
| 3 | [Component](03-component.md) | The parts inside the book library app | Developers |
| 4 | [Code](04-code.md) | The book entity, from the database schema | Developers |
| + | [Deployment](05-deployment.md) | Where the parts run on a student computer | Developers |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and
   components) and a one-line responsibility.
2. Every arrow points one way and has a label: what it does, and the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. A diagram has at most about 15 to 20 elements. Larger areas are split.
5. Names are the same on every level, in arc42, in the ADRs and in the RTM. The names are listed in
   the [Docs as Code guide](../01-docs-as-code/README.md).
6. Only what exists. Every element and arrow is backed by code or config. Platform behaviour that the
   code uses (for example the browser storing a value) is marked `(inferred)` where the repository
   does not state it.

The system is a collection of exercises, so it has no deployment target. Level 5 and the cloud views
do not apply. Level 4 is written only for the book entity, the one domain model in the code.
