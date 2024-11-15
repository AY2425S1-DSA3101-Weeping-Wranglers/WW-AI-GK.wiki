# Knowledge Graph Construction Overview

## Purpose
This page provides an overview of the objectives and design principles behind constructing the knowledge graph from the extracted entities and relationships in ECM data.

## Goals
- Integrate diverse data sources into a unified knowledge graph.
- Ensure scalability and reliability to support large volumes of data.
- Design a structure that reflects complex relationships and enables advanced querying.

## Graph Data Model
The knowledge graph will represent a robust model of the ECM data, including:
- **Nodes**: Representing entities (Company,Country,Industry,Region,Sector).
- **Edges**: Defining relationships between entities ("COMPETES_WITH","HEADQUARTERS_IN","IS_IN" ,"IS_INVOLVED_IN", "OPERATES_IN","PART_OF","SUBSIDIARY_OF","SUPPLIES_TO").

<img src="https://github.com/AY2425S1-DSA3101-Weeping-Wranglers/WW-AI-GK/blob/main/misc/AIKG-Graph-Data-Model.png" width="800">

### Node Definitions

| Node Label    | Description                                       |
|---------------|---------------------------------------------------|
| Company       | Represents a business entity                      |
| Country       | Represents a country or nation                    |
| Region        | Represents a geographical or organisational area  |
| Sector        | Represents a high-level industry sector           |
| Industry      | Represents a specific industry within a sector    |

### Relationship Definitions

1. **COMPETES_WITH**
   - Indicates that two companies are direct competitors.
   - `(CompanyA)-[:COMPETES_WITH]->(CompanyB)`

2. **HEADQUARTERS_IN**
   - Specifies the location of a company’s headquarters.
   - `(Company)-[:HEADQUARTERS_IN]->(Country)`

3. **IS_IN**
   - Defines a country’s location within a geographical region.
   - `(Country)-[:IS_IN]->(Region)`

4. **IS_INVOLVED_IN**
   - Defines the industry involvement of a company.
   - `(Company)-[:IS_INVOLVED_IN]->(Industry)`

5. **OPERATES_IN**
   - Indicates the geographical regions where a company is active.
   - `(Company)-[:OPERATES_IN]->(Country)`

6. **PART_OF**
   - Signifies the classification of an industry.
   - `(Industry)-[:PART_OF]->(Sector)`

7. **SUBSIDIARY_OF**
   - Defines a subsidiary relationship where one company is owned by another.
   - `(CompanyA)-[:SUBSIDIARY_OF]->(CompanyB)`

8. **SUPPLIES_TO**
   - Indicates a supplier relationship between two companies.
   - `(CompanyA)-[:SUPPLIES_TO]->(CompanyB)`

# Ontology Management System

## Purpose
The ontology management system maintains uniform standards across the knowledge graph to avoid inconsistencies and misinterpretations. This ensures a structured and accurate representation of data, enabling efficient querying and analysis.

## Key Features
- **Standardised Labels**: All entities and relationships are assigned standard labels based on the schema, ensuring consistency across the knowledge graph.
- **Schema Enforcement**: Defines and enforces constraints (e.g., unique identifiers for entities) to maintain data integrity.
- **Entity Disambiguation**: Utilises semantic indexes to perform accurate matching of nodes.

## Implementation
The ontology system maintains conformance to our pre-defined schema using constraints and indexes for graph nodes. This approach ensures data consistency, fast querying, and accurate node matching.

## Constraints
Constraints in Neo4j help ensure data integrity by enforcing rules that the database must follow. This section outlines how constraints are defined and applied in the knowledge graph construction process, ensuring consistency and uniqueness of node identifiers, relationships, and properties.

## Constraints

1. **Uniqueness Constraints**
   - **Purpose**: Ensure that a property or combination of properties on nodes is unique across the graph.
   - **Example**: We enforce uniqueness on `Country` nodes based on their `name` property so that no two countries share the same name.
   - **Cypher Query**: 
     ```cypher
     CREATE CONSTRAINT country_name_unique IF NOT EXISTS FOR (c:Country) REQUIRE c.name IS UNIQUE
     ```

2. **Node Key Constraints**
   - **Purpose**: Ensure that a set of properties uniquely identifies a node. This is a more general form of constraint when a combination of properties must be unique.
   - **Example**: We ensure that every `Industry` node must have a `gics` property.
   - **Cypher Query**:
     ```cypher
     CREATE CONSTRAINT industry_gics_key IF NOT EXISTS FOR (i:Industry) REQUIRE i.gics IS NODE KEY
     ```
## Semantic Indexes

### **Full-Text Indexes**
**Full-text indexes** allow our graph to recognise entities regardless of the specific term used. For example, 'United States' has aliases like 'America' and 'USA’ and 'Microsoft' might appear as 'Microsoft Corp,'. Recognising these aliases and maintaining these indexes allow us to accurately and efficiently match entities in various contexts.

The following Cypher query demonstrates the creation of a full-text index for the `aliases` property on `Country` nodes:

```cypher
CREATE FULLTEXT INDEX country_aliases_index IF NOT EXISTS
FOR (c:Country) ON EACH [c.aliases]
```

The following Cypher query demonstrates how this full-text index can be used to retrieve the correct `Country` Nodes:
```cypher
CALL db.index.fulltext.queryNodes('country_aliases_index', $country_name)
    YIELD node AS country, score AS country_score
WHERE country_score > 1
RETURN country.iso3 AS iso3;
```

### **Vector Indexes**
A **vector index** is a powerful tool used to facilitate **similarity-based searches** in a graph database. It allows us to find nodes that are semantically similar to a given input. This is particularly useful for matching entities that have similar descriptions or context, even if they don’t share exact keywords or attributes.

In a vector index, each node can have a vector property that encodes its descriptive information. For example, an industry node could have an embedding (a vector) that represents the textual description of that industry. By creating a vector index on this property, the system can efficiently perform similarity searches, allowing us to query for other nodes that are semantically close to the given description.

We used the all-MiniLM-L6-v2 model by Microsoft - a compact and efficient transformer model designed for creating sentence embeddings.

The following describes how the `embedding` property on `Industry` nodes was created.

```python
EMBEDDING_MODEL = SentenceTransformer("all-MiniLM-L6-v2")
industry_desc_embed = EMBEDDING_MODEL.encode(industry['description'].to_numpy())
industry['embedding'] = list(map(list, industry_desc_embed))
```

The following Cypher query demonstrates the creation of a vector index for the `embedding` property on `Industry` nodes:

```cypher
CREATE VECTOR INDEX industry_description_index IF NOT EXISTS
FOR (i:Industry)
ON i.embedding
OPTIONS { indexConfig: {
    `vector.quantization.enabled`: false
}}
```

The following Cypher query demonstrates how this full-text index can be used to retrieve the correct `Industry` Nodes:
```cypher
CALL db.index.vector.queryNodes('industry_description_index', 10, $embedding)
    YIELD node AS i, score AS industry_score
WHERE industry_score > 0.7
RETURN i.gics AS gics;
```

# Data Sources
In this section, we list our data sources and how they were used for the knowledge graph.

1. [UN Stats](https://unstats.un.org/unsd/methodology/m49/overview/)
   - Region Nodes (m49, name)
   - Country Nodes (iso3, iso2, name)
   - IS_IN Relationships
2. [Country Aliases](https://www.kaggle.com/datasets/wbdill/country-aliaseslist-of-alternative-country-names)
   - aliases property for Country Nodes
3. [Corporate Tax Rates](https://taxfoundation.org/data/all/global/corporate-tax-rates-by-country-2023/)
   - corporate_tax_rate property for Country Nodes
4. [World Bank Open Data](https://data.worldbank.org/)
   - gdp, population, pv properties for Country nodes
5. [Global Industry Classification Standards](https://github.com/bautheac/GICS)
   - Sector Nodes (gics, name)
   - Industry Nodes (gics, name, description)
   - PART_OF Relationships
6. Extracted data from [SEC 10-K Filings](https://sec-api.io/resources/extract-textual-data-from-edgar-10-k-filings-using-python)
   - Country Nodes, all their properties and relationships.


#  Graph Construction and Fact-Checking Process

This document outlines the key functions responsible for constructing a knowledge graph, adding edges to Neo4j, and performing fact-checking using an external API. The overall goal is to ensure that the graph is built step-by-step, with systematic validation through fact-checking before new edges are added.

**Process Breakdown:**
- **Grouping:**  
  Edges are grouped by the source node (`src_key_value`) and relationship type (`edge_label`). For each group, the function constructs a Cypher query to add the relationship to the graph.
- **Cypher Query Construction:**  
  A Cypher `MERGE` query is generated to ensure that the edges are added to the graph. This query uses the source and destination node keys along with their associated properties.
- **Execution:**  
  The constructed query is executed using `graph_utils.execute_query_with_params` to insert the edges into the graph.

