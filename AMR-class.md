An `AMR` object has fields `id`, `tokens`, `root`, `nodes`, `edges`, and `metadata`. This class provides a simple interface for accessing and operating on AMRs. 

For AMR `amr`, the most useful fields are 
- `amr.tokens`: a list of strings, e.g., `['Dogs', 'chase', 'cats', '.']`
- `amr.nodes`: a dictionary mapping node ids to concepts, e.g., `{'1':'chase-01', '1.1':'dog', '1.2':'cat'}`
- `amr.edges`: a list of triples of the form `(source id, relation, target id)`, e.g., `[('1', ':ARG0', '1.1'), ('1', ':ARG1', '1.2')]`

A few notes about implementation: (1) This `AMR` class treats AMR attributes as nodes rather than using a separate field. (2) Inverse edges are NOT normalized, so an edge `('a', ':ARG0', 'b')` is different from an edge `('b', ':ARG0-of', 'a')`. That design choice was made to make it easier to think of an AMR as a DAG structure.

The design philosophy of this class centers around keeping things simple. For a more versatile AMR class, you may look at the [PENMAN library](https://github.com/goodmami/penman).