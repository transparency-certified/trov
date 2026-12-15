# Agents working with TROV

This repository holds the RDF files for TROV, the Transparent Research Object
Vocabulary: `0.2/trov.ttl`, `0.1/trov.ttl` and `prerelease/trov.ttl`. They are published at
https://w3id.org/trace/trov/ through trace-vocabularies.

## What these files can and cannot tell you

Like any RDF vocabulary, `trov.ttl` makes only positive statements about the terms
it describes. RDF cannot say that no other terms belong to the TROV namespace, nor
that the properties given for a term are all of its properties. A term missing from
`trov.ttl` is therefore not thereby disallowed, and the file cannot by itself
determine whether a document uses TROV correctly.

- For a numbered release of TROV, `trov.ttl` can be considered accurate, though not complete.
- For a development version (marked draft in `owl:versionInfo`), `trov.ttl` may be
  incomplete and may contradict tro-checks and the Specification. The expectations
  enforced by tro-checks are authoritative.

## Where to look instead

- Which TROV terms and structures are valid: tro-checks,
  https://github.com/transparency-certified/tro-checks
- What the terms mean: the TRACE Specification,
  https://transparency-certified.github.io/trace-specification/
