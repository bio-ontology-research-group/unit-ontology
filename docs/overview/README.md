# Units of Measurement Ontology (UO) at a glance

![Units of Measurement Ontology (UO) overview: Units](overview.svg)

Drawn from UO 2026-10-12. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Units | Concentration unit (60), Dimensionless unit (53), Volume unit (46), Radiation unit (43), Length unit (37), Density unit (33), Light unit (33), Mass unit (33), Information unit (26), Time unit (23), Prefix (21), Area unit (18) |

## Relationships on the map

- Radiation unit → `has prefix` → Prefix
- Density unit → `has prefix` → Prefix
- Concentration unit → `has prefix` → Prefix
- Mass unit → `has prefix` → Prefix

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
