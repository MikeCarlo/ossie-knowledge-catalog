# OSSIE Knowledge Catalog: the master Enterprise OSSIE item

*Idea notes from Mike Carlo, captured December 7–8, 2026. This is a working brainstorm, not a spec.*

## The idea in one paragraph

Each data platform keeps its own catalogs, and the same business thing is defined again in each one. Apache Ossie is the common language that describes all of those catalogs. The **OSSIE Knowledge Catalog** adds a layer above them: one metadata-only **master Enterprise OSSIE item** per business concept. That item brings together everything defined about the concept across every platform, records which source is the truth for each property, and shows where definitions are missing or where platforms have drifted out of sync, so an agent or a person can fix them.

## 1. Catalogs by platform, with OSSIE as the common language

The OSSIE semantic model format works like a catalog. Each platform can hold **multiple** catalogs:

| Platform | Catalog examples | What it can add |
|---|---|---|
| Databricks | Unity Catalog catalogs and schemas (`catalog.schema.table`), metric views | Tables, columns, data types, and possibly metrics and relationships in metric views |
| Microsoft Fabric Lakehouse | Lakehouses, often holding shortcuts to Databricks tables | The physical tables and their columns |
| Fabric Lakehouse semantic view | Semantic views over Lakehouse tables, already in OSSIE format | Relationships, richer metadata, and DAX |
| Power BI semantic model | One model per reporting area | Renamed columns, relationships, and report-oriented metrics written in DAX |

Converters turn each of these catalogs into its own OSSIE document. Converters already exist for Databricks and for Power BI semantic models. A **Lakehouse semantic view should already be in OSSIE format**, so it does not need converting. What is missing is a converter that connects to a Lakehouse and gets **all of its tables**, then makes them OSSIE. A prototype Fabric Lakehouse converter is being built for exactly that. It reads a Lakehouse through the Fabric API, lists its schemas and tables, maps everything that fits the OSSIE spec into OSSIE objects, and puts everything else in `nonportable_extensions`.

In a typical flow, the data is engineered in Databricks, exposed in a Fabric Lakehouse through a shortcut, enriched in a Lakehouse semantic view, and finally shaped into a Power BI semantic model. Each hop can rename things and add metadata.

## 2. Concepts at the enterprise scale

A **concept** is a business entity, such as `Dim Customer`, that exists as a physical object in more than one place. For example:

- `dim_customer` is a table in Databricks, possibly with metrics attached.
- The same table appears in the Lakehouse, perhaps through a shortcut, and may be described by a Lakehouse semantic view that can include DAX.
- The same table appears in the Power BI semantic model, which renames columns, adds relationships, and adds report metrics in DAX.

These are three or more physical objects that all represent the same thing. The concept is the single enterprise-level entry that stands for all of them. The **ontology is the glue**: its relationships tie each concept to its physical copies and tie concepts to each other.

### What OSSIE already provides

- The **ontology layer** (Layer 4, `ontology/ontology.md`) defines an ontology as "a conceptual model of enterprise data" made of concepts and relationships. Concepts can carry an `iri` as a global identifier and free-form `annotations`.
- A **mapping document** (`ontology/mapping.json`) links exactly one semantic model to one ontology, down to individual fields. When several semantic models map to the same ontology, each one gets its own mapping document. So one global `Customer` concept can be linked to its Databricks, Lakehouse, and semantic model copies through separate mappings.
- The core model lets datasets, fields, relationships, and metrics carry `description` and `ai_context`. `ai_context` can include `synonyms`, `instructions`, and `examples`. Fields also have a `label`.
- Metric and field expressions can carry a portable `sql` form (`OSSIE_SQL_2026`) plus vendor versions in `nonportable_dialects`, including `DATABRICKS` (Databricks SQL) and `DAX`.

### What OSSIE does not provide yet

- Nothing groups all the platform catalogs, the ontology, and the mapping documents into one enterprise catalog.
- Nothing records which source is the **source of truth** for a property, or who owns it.
- Nothing records gaps or disagreements between copies.

## 3. Master data on a concept

A table like `Dim Customer` has master data metadata, including:

- Column names
- Alias column names
- Column data types
- Descriptions
- AI context
- Synonyms

Not every platform carries all of these. And the same kind of property can be defined in more than one layer:

- **Relationships** can be defined in Databricks metric views, the Lakehouse semantic view, or the Power BI semantic model.
- **Descriptions** can be defined in all three layers.
- **Metrics** can be written in SQL (for example Databricks SQL or metric views) or in DAX (Lakehouse semantic views or the semantic model).

So no property type has a fixed home. The catalog has to collect every copy, wherever it lives.

## 4. The master Enterprise OSSIE item

The concept and all of its physical items combine into **one master data metadata item**. It is an **Enterprise OSSIE item** that holds everything known about the concept:

- The concept itself (for example `Dim Customer`).
- Every physical copy: the Databricks table or metric view, the Lakehouse table or semantic view, and the semantic model table.
- Every property from those copies: columns, aliases, data types, descriptions, AI context, synonyms, relationships, and metrics.
- For each property, **the value and the source of truth** for that value, meaning where it is built and who is responsible for it.

The item is **metadata only**. It holds no table data.

### A human defines the truth

A person decides what the truth is. The tool collects the copies and points out problems, but it does not choose which copy is correct. A person decides which value or source is the truth for each property and who owns it, and that decision is recorded on the Enterprise item. Agents and later checks then compare against what the person chose.

### Finding gaps and drift

Because the item centralizes all the metadata, it can check when the different compute items are out of sync. It surfaces two kinds of problems for an agent or a person to fix:

- **Gaps:** a property that no source defines, such as a column with no description in any layer.
- **Discrepancies:** copies of the same property that disagree, such as two different descriptions, a data type that changed between layers, or relationships that differ between a metric view and the semantic model.

Metrics need care when comparing. A SQL metric and a DAX metric for the same measure will not match as text, so comparing them word for word would flag false conflicts. They need to be compared by meaning, or confirmed by a person.

## 5. Sketch: where the pieces fit

```mermaid
flowchart TB
  E["Master Enterprise OSSIE item<br/>Concept: Dim Customer<br/>metadata only, value + source of truth per property"]
  O["Enterprise ontology<br/>concepts and relationships (the glue)"]
  D["Databricks catalogs<br/>tables, metric views"]
  L["Fabric Lakehouses<br/>shortcuts, semantic views"]
  P["Power BI semantic models"]
  O --- E
  D -- "OSSIE document + mapping" --> E
  L -- "OSSIE document + mapping" --> E
  P -- "OSSIE document + mapping" --> E
  H["Human defines truth"] --> E
  E --> F["Gaps and out-of-sync definitions<br/>flagged for an agent or human to fix"]
```

## 6. Open questions

These were raised but not decided:

1. **Format.** Should the Enterprise item be a valid OSSIE document that keeps source-of-truth and conflict details in `nonportable_extensions`, or a new document type built on OSSIE? The first stays readable by any OSSIE tool. The second is cleaner but would not validate against the current spec.
2. **Granularity of truth.** Is the source of truth set per property type (for example "descriptions always come from the semantic model") or per individual property?
3. **Who owns it.** Does "who owns this property" mean the platform, or also a team or person?
4. **Choosing the truth.** Can a person only pick one of the existing copies as the truth, or also write a new value that no layer has yet?
5. **Unset truth.** Should a property with no human decision show as "truth not set" rather than defaulting to one copy?
6. **Grouping.** Does the global layer need to group catalogs, for example by domain (Sales, Finance) or environment (dev, prod), or is one flat enterprise ontology enough?
7. **The viewer application.** What should the application look like that lets users observe the catalog, the concepts, their copies, and the flagged gaps and discrepancies?

## Related work

- [apache/ossie](https://github.com/apache/ossie): the OSSIE spec, including the ontology and mapping specifications.
- [apache/ossie-converters](https://github.com/apache/ossie-converters): platform converters.
- [MikeCarlo/ossie-converters pull #2](https://github.com/MikeCarlo/ossie-converters/pull/2): prototype Fabric Lakehouse to OSSIE converter.
- [MikeCarlo/ossie-cli](https://github.com/MikeCarlo/ossie-cli): the OSSIE CLI that runs converters.
