- Base:
  - `mlir-pure`:  MLIR Generic assembly format AST
  - `circt-pure`: Library of CIRCT MLIR dialects (Currently planned: `hw`, `comb`, `seq` and sized integer primitives)
  - `circt-builder`: Generating CIRCT modules incrementally
  - `scirt`: Statically typed hardware generator DSL
- Applications:
  - `kokoika`: A minimalistic guarded atomic action DSL, based roughly on [Koika][koika]

[koika]: https://github.com/mit-plv/koika