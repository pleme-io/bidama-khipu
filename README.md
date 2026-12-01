# bidama-khipu

khipu (khipu): the Andean knotted-cord record, each knot a fact and each cord hung from a cord — blue's knowledge graph: RDF terms as a closed sum, quads, and N-Triples and N-Quads read and written, each line judged alone (`docs/KHIPU.md`)

khipu (khipu): a blue bidama: the Andean knotted-cord record, each knot a fact and each cord hung from a cord — blue's knowledge graph

## Use

In a project's Bluefile:

```
source("bidama-khipu", "github:pleme-io/bidama-khipu", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("khipu", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/khipu/khipu.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/khipu` with its history.
