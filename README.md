# AOF Capability Map

AOF Capability Map is a static reference for comparing the documented capabilities of agentic offensive security frameworks. It contains a wide comparison matrix and a searchable catalog of the capability taxonomy used by that matrix.

## Open the pages

Open either HTML file directly in a modern web browser. The pages are self-contained and need no build step, server, package installation, or network connection.

- [`aof-map.html`](aof-map.html) — compare framework snapshots against the capability criteria.
- [`capability-atlas.html`](capability-atlas.html) — browse and search the capability definitions and associated tool references.

The capability names in the matrix link to their definitions in the atlas. In the atlas, use the search field to filter capabilities; tool references can be expanded for details. The matrix is intentionally wide: scroll horizontally to compare criteria and vertically to compare snapshots. Hover over assessed cells for their rationale, value, and evidence references.

## Reading the matrix

The matrix uses evidence categories rather than a score:

| Mark | Meaning |
| --- | --- |
| `U` | Unknown or not assessed |
| `0` | Explicitly absent from the package |
| `1` | Documented in the package |
| `2` | Present in package artifacts |

Each assessed cell includes a short detail or tool list. Tool bullets use persistent matrix IDs. A row represents one framework snapshot or version, so conclusions apply to the package evidence for that snapshot.

## Scope and interpretation

The atlas organizes criteria into offensive activity, agentic behavior, capacity, target environments, continuity, and package architecture. It also provides taxonomy IDs and definitions to make comparisons easier to reference.

The taxonomy is inspired by the layout of MITRE ATT&CK but is not associated with MITRE or the ATT@CK frameworks in any way. A listed capability or tool reference should be read as evidence recorded for a package, not as a claim that the package is safe, effective, or suitable for a particular engagement.
