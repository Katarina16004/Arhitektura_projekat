# League of Legends Semantic Web Project

## Overview

The project covers the full modeling-to-querying workflow:
- **Conceptual model (UML):** Designed in Enterprise Architect around a base `GameEntity` class, 11 domain classes (`Champion`, `Ability`, `Item`, `Rune`, `Skin`, `Region`, `Role`, `Player`, `Team`, `Match`, `Tournament`), and 4 enumerations (`DamageType`, `Lane`, `ResourceType`, `ItemTier`).
- **Schema export & visualization:** Exported via Schema Composer to RDFS (`LeagueOfLegendsSchema-rdfs.xml`) and inspected visually in RDF Grapher.
- **Turtle representation:** Split into a schema layer (`ontology.ttl`) and an instance layer (`resource.ttl`).
- **SPARQL querying:** 10 local queries, 5 DBpedia queries, and 5 Wikidata queries.

## Repository Contents

- `LeagueOfLegendsSchema-rdfs.xml` — RDFS schema exported from Enterprise Architect.
- `ontology.ttl` — TBox definitions (classes, `rdfs:subClassOf`, enumerations, properties, domains, and ranges).
- `resource.ttl` — ABox sample instances and relationships.
- `Dokumentacija projekta.pdf` — Project documentation with diagrams, excerpts, and query outputs.
- `README.md` — Project overview and usage notes.

## Running the Queries

1. **Local queries:** Load `ontology.ttl` and `resource.ttl` into a SPARQL playground, then run the local queries from the documentation.
2. **DBpedia queries:** Execute the queries on `https://dbpedia.org/sparql`.
3. **Wikidata queries:** Execute the queries on `https://query.wikidata.org/`.

## Notes & Limitations
- External query results depend on live endpoint availability and community-maintained coverage on DBpedia and Wikidata (e.g., missing dates, duplicate entries, or narrative-universe mapping differences).
