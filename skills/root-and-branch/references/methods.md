# Type-design and decomposition references

These sources establish the underlying type-system, boundary-parsing, and system-decomposition principles applied in [`SKILL.md`](../SKILL.md).

| Principle | Contribution to root-cause elimination | Source |
| --- | --- | --- |
| Parse, don't validate | Turn boundary checks into invariant-carrying newtypes (`Raw -> Result<Validated, Err>`) so downstream functions receive structural guarantees rather than re-checking preconditions. | [King, Parse, don't validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-dont-validate/) |
| Section–retraction and prism boundary laws | Pair boundary parsing (`parse : Raw -> Result<Valid, Err>`) with canonical encoding (`encode : Valid -> Raw`, `parse(encode(v)) = Ok(v)`), distinguishing strict canonical inputs (`encode(parse(r)?) = r`) from quotient normalizers (`encode(parse(r)?) = norm(r)`). | [Pickering, Gibbons, and Wu, Profunctor Optics: Modular Data Accessors](https://arxiv.org/abs/1703.10857) |
| Relational parametricity and Theorems for Free (`∀α`) | Parameterize structural passes, caches, and containers over unconstrained type variables `<Item>` or rank-2 ghost brands `<'id>` so structural code provably cannot inspect or forge inner element values. | [Wadler, Theorems for Free!](https://people.mpi-sws.org/~dreyer/tor/papers/wadler.pdf) |
| Make illegal states unrepresentable | Align type cardinality with valid domain states (`\|Type\| == \|ValidStates\|`), replacing boolean bags and parallel `Option` fields with closed sum types. | [Minsky, Effective ML Revisited](https://blog.janestreet.com/effective-ml-revisited/) |
| Information-hiding module boundaries | Decompose modules around design invariants and representation secrets rather than execution steps so representation invariants have one owner. | [Parnas, On the Criteria To Be Used in Decomposing Systems into Modules](https://dl.acm.org/doi/10.1145/361598.361623) |
| Essential vs. accidental complexity | Distinguish genuine domain requirements from compensating adapters accreted around early scaffolding before entrenching them in types. | [Brooks, No Silver Bullet — Essence and Accident in Software Engineering](https://www.cs.unc.edu/techreports/86-020.pdf) |
| Keeping secrets and single canonical paths | Avoid maintaining two subtly diverging paths or cached shadow booleans for one fact unless justified and checked against a clear recomputation spec. | [Lampson, Hints for Computer System Design](https://dl.acm.org/doi/10.1145/800217.806614) |
