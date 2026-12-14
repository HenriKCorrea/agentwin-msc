# DTDL Substation Knowledge Graph - Frozen Kickoff Scope

## Status

Scope confirmed on 2026-12-14. Implementation is intentionally deferred to a
subsequent work session.

## Research Purpose

The first milestone will validate a deterministic projection from a reduced
DTDL v2 model and concrete twin instances into an inspectable RDF knowledge
graph. The graph must answer a fixed set of competency questions.

This milestone does not yet demonstrate A2A/MCP interoperability, LLM-mediated
semantic negotiation, cross-domain integration, or production scalability.

## Scope Decisions

1. Use one `Substation`-centered aggregate, not one disconnected node.
2. Include DTDL interface definitions and concrete twin instances.
3. Keep `KTWIN`, `Eclipse Ditto`, Kubernetes, MCP, and A2A outside this
   milestone.
4. Use deterministic graph traversal/querying for answers. Keep an LLM outside
   the answer path.
5. Materialize the result as an explicit RDF graph rather than treating raw
   DTDL JSON as the knowledge graph.
6. Support the DTDL v2 constructs required by the slice:
   - `Interface`
   - `Property`
   - `Relationship`
   - `extends`
7. Defer `Telemetry`, `Component`, `Command`, and complex DTDL schemas.
8. Use a faithful reduced slice of the published Energy Grid ontology. Preserve
   DTMIs, content names, inheritance, and relationship meanings; simplify only
   by omission.
9. Use only open-source tooling, with Python, RDFLib, pytest, JSON fixtures,
   and Turtle output as the preferred initial stack.
10. Keep DTDL schema declarations and twin instances in the same RDF graph as
    distinguishable schema and instance layers.
11. Use a repository-local vendor-neutral instance fixture format with:
    - `$dtId`
    - `$model`
    - scalar properties
    - relationship records shaped as `{ "relationship": "...",
      "target": "..." }`
12. Keep platform payload conversion behind a future adapter boundary.
13. Validate inputs strictly. Reject undeclared properties and relationships,
    dangling relationship targets, and targets whose model is incompatible
    with the DTDL relationship target.
14. Evaluate questions against fixed, fixture-derived expected structured
    results.

## Why an Explicit RDF Materialization

DTDL v2 is a model declaration format, not a persisted instance graph or query
engine. Raw DTDL JSON contains declarations and unresolved references; it does
not itself provide instance identifiers, an inheritance-complete type view,
inverse relationship traversal, or multi-hop query semantics. Loading JSON is
also not equivalent to obtaining RDF merely because DTDL uses JSON shape and
context.

An explicit projection makes every design choice traceable:

- an interface DTMI becomes an RDF class;
- an instance `$model` becomes `rdf:type`;
- a concrete property becomes an RDF literal value;
- a relationship occurrence becomes a labeled RDF edge;
- `extends` becomes an explicit schema relationship.

This produces a small, standards-based graph that supports deterministic
path traversal, SPARQL queries, export to Turtle, and independent validation.

## Minimal Aggregate

The concrete fixture will contain:

- one `Substation`
- one `PowerTransformer`
- one `Location`
- one `PositionPoint`
- one `CoordinateSystem`
- the abstract interfaces required for the selected `extends` chain

Required semantics include:

- `Substation -> Equipments -> PowerTransformer`
- inherited `PowerSystemResource -> Location`
- `Location -> PositionPoints -> PositionPoint`
- `Location -> CoordinateSystem`

The `PowerTransformerEnd` and electrical load entities remain outside this
increment because capacity reasoning is not part of the kickoff milestone.

## RDF Naming Policy

- Identify each twin by a stable RDF URI derived from `$dtId`.
- Identify each DTDL model by its exact DTMI.
- Derive property and relationship predicate URIs from the declaring
  interface DTMI plus the DTDL content name.
- Keep the namespace and transformation function centralized and covered by
  tests.

## Competency Questions

The initial question suite will answer:

1. What is the substation's identity and DTDL model?
2. What is the value of a selected scalar substation property?
3. Which equipment is directly connected to the substation?
4. Which substation contains a given power transformer when traversing the
   graph in reverse?
5. What geographic position and coordinate reference system are associated
   with the substation through the inherited location path?

Answers will be structured JSON bindings with:

- question ID
- ordered result columns
- ordered rows
- expected value types

Natural-language rendering is deferred to a later layer.

## Required Evidence Bundle

Implementation of the frozen scope will produce:

- reduced DTDL v2 JSON model files
- one concrete instance fixture
- deterministic DTDL-to-RDF projection code
- exported Turtle graph
- competency-question definitions
- expected structured answers
- RDF and validation tests
- a short usage README
- an ADR documenting the projection decision

The test suite will include at least these invalid fixtures:

- undeclared property
- undeclared relationship
- dangling target
- relationship target with an incompatible model

## Completion Criteria

The milestone is complete when a local reproducible command:

1. loads the `Substation`-centered DTDL models and instance fixture;
2. validates model and instance consistency;
3. materializes the RDF schema and instance layers;
4. exports the graph;
5. answers all five competency questions with exact expected bindings; and
6. rejects the required invalid fixtures with explicit errors.

## Research Claim Boundary

Success supports only the following claim:

> A faithful reduced DTDL v2 slice can be deterministically projected into RDF,
> validated, and queried to answer local substation competency questions.

It does not establish that:

- an agent can autonomously negotiate cross-domain semantics;
- an LLM selected the correct queries;
- KTWIN and Eclipse Ditto are interoperable;
- the projection scales to production workloads; or
- a single local graph resolves the thesis's cross-domain scenario.

## Next Work Session

Begin with an ADR and fixture specification before implementing the loader.
Confirm the exact upstream DTMIs and content declarations from the Energy Grid
ontology when constructing the faithful reduced model slice.
