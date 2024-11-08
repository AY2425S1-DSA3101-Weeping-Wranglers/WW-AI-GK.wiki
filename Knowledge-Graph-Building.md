# Knowledge Graph Construction Overview

## Purpose
This page provides an overview of the objectives and design principles behind constructing the knowledge graph from the extracted entities and relationships in ECM data.

## Goals
- Integrate diverse data sources into a unified knowledge graph.
- Ensure scalability and reliability to support large volumes of data.
- Design a structure that reflects complex relationships and enables advanced querying.

## Structure and Requirements
The knowledge graph will represent a robust model of the ECM data, including:
- **Nodes**: Representing entities (e.g.Company,Country,Industry,Region,Sector).
- **Edges**: Defining relationships between entities (e.g., "COMPETES_WITH","HEADQUARTERS_IN","IS_IN" ,"IS_INVOLVED_IN", "OPERATES_IN","PART_OF","SUBSIDIARY_OF","SUPPLIES_TO").

Our design aims to support continuous data updates and seamless integration of new data sources.

# Neo4j Connection and Query Execution

## Overview
This section describes the integration with the Neo4j graph database, including connection setup, query execution, and utility functions. The code provided establishes a connection to Neo4j, defines functions for executing Cypher queries, and includes operations for resetting the graph and constraints.

### Key Features:
- **Neo4j Connection Setup**: Utilizes environment variables for configuration, ensuring flexibility and security.
- **Query Execution**: Functions to execute Cypher queries with or without parameters.
- **Graph Management**: Utility functions for resetting the graph and constraints.

---

## Environment Configuration
The code starts by loading environment variables using the `dotenv` module. This ensures that sensitive information, such as the URI and credentials for connecting to Neo4j, are securely handled.

```
import dotenv
import os

dotenv.load_dotenv()

# Set URI and AUTH variables from environment variables
URI = os.getenv("NEO4J_URI")
AUTH = (os.getenv("NEO4J_USER"), os.getenv("NEO4J_PASSWORD"))

# establishes a connection to the Neo4j database
try:
    with GraphDatabase.driver(URI, auth=AUTH) as driver:
        driver.verify_connectivity()
except ServiceUnavailable:
    URI = URI.replace("neo4j+s", "neo4j+ssc")
    with GraphDatabase.driver(URI, auth=AUTH) as driver:
        driver.verify_connectivity()

print("Connection to graph database established.")
```
#  Graph Construction and Fact-Checking Process

This document outlines the key functions responsible for constructing a knowledge graph, adding edges to Neo4j, and performing fact-checking using an external API. The overall goal is to ensure that the graph is built step-by-step, with systematic validation through fact-checking before new edges are added.

**Process Breakdown:**
- **Grouping:**  
  Edges are grouped by the source node (`src_key_value`) and relationship type (`edge_label`). For each group, the function constructs a Cypher query to add the relationship to the graph.
- **Cypher Query Construction:**  
  A Cypher `MERGE` query is generated to ensure that the edges are added to the graph. This query uses the source and destination node keys along with their associated properties.
- **Execution:**  
  The constructed query is executed using `graph_utils.execute_query_with_params` to insert the edges into the graph.

# Ontology Management System

## Purpose
The ontology management system maintains uniform standards across the knowledge graph to avoid inconsistencies and misinterpretations. This ensures a structured and accurate representation of data, enabling efficient querying and analysis.

## Key Features
- **Standardized Labels**: All entities and relationships are assigned standard labels based on the schema, ensuring consistency across the knowledge graph.
- **Schema Enforcement**: Defines and enforces constraints (e.g., unique identifiers for entities) to maintain data integrity.
- **Label Hierarchies**: Establishes parent-child relationships for entities and relationships, allowing for category-based querying and streamlined data access.

## Implementation
The ontology system uses a pre-defined schema to ensure:
- **Consistency**: Entities and relationships conform to a unified format that aligns with the project’s standards.
- **Interoperability**: Seamless integration with external data sources and platforms by adhering to standardized relationship types.

### Example Schema

| Entity Type   | Label            | Description                                       |
|---------------|------------------|---------------------------------------------------|
| Company       | `Company`        | Represents a business entity                      |
| Country       | `Country`        | Represents a country or nation                    |
| Region        | `Region`         | Represents a geographical or organizational area  |
| Sector        | `Sector`         | Represents a high-level industry sector           |
| Industry      | `Industry`       | Represents a specific industry within a sector    |

### Relationship Definitions

1. **COMPETES_WITH**
   - **Definition**: Indicates that two entities (usually companies) are direct competitors.
   - **Usage Example**: `(CompanyA)-[:COMPETES_WITH]->(CompanyB)`

2. **HEADQUARTERS_IN**
   - **Definition**: Specifies the location of a company’s headquarters.
   - **Usage Example**: `(Company)-[:HEADQUARTERS_IN]->(Country)`

3. **IS_IN**
   - **Definition**: Defines an entity’s location within a geographical or organizational boundary.
   - **Usage Example**: `(Country)-[:IS_IN]->(Region)`

4. **IS_INVOLVED_IN**
   - **Definition**: Links an entity to an activity or event in which it participates.
   - **Usage Example**: `(Company)-[:IS_INVOLVED_IN]->(Industry)`

5. **OPERATES_IN**
   - **Definition**: Indicates the geographical regions where an organization is active.
   - **Usage Example**: `(Company)-[:OPERATES_IN]->(Country)`

6. **PART_OF**
   - **Definition**: Signifies that one entity is part of a larger group or organization.
   - **Usage Example**: `(Industry)-[:PART_OF]->(Sector)`

7. **SUBSIDIARY_OF**
   - **Definition**: Defines a subsidiary relationship where one company is owned by another.
   - **Usage Example**: `(CompanyA)-[:SUBSIDIARY_OF]->(CompanyB)`

8. **SUPPLIES_TO**
   - **Definition**: Indicates a supplier relationship between two companies.
   - **Usage Example**: `(CompanyA)-[:SUPPLIES_TO]->(CompanyB)`

# Constraints and Indexes for Graph Nodes

## Overview
This section defines the constraints and indexes applied to the nodes in the knowledge graph to ensure data integrity, efficient querying, and effective node disambiguation.

## Benefits
- **Uniqueness Constraints**: Prevent duplicates.
- **Full-Text Indexes**: Improve search flexibility with name aliases.
- **Vector Indexes**: Enhance similarity search for data analysis.

By using these constraints and indexes, the graph ensures data consistency, fast querying, and accurate node matching.

## Constraints
Constraints in Neo4j help ensure data integrity by enforcing rules that the database must follow. This section outlines how constraints are defined and applied in the knowledge graph construction process, ensuring consistency and uniqueness of node identifiers, relationships, and properties.

## Types of Constraints

1. **Uniqueness Constraints**
   - **Purpose**: Ensure that a property or combination of properties on nodes is unique across the graph.
   - **Example**: We might enforce uniqueness on `Country` nodes based on their `name` property so that no two countries share the same name.
   - **Cypher Query**: 
     ```
     graph_utils.execute_query('''CREATE CONSTRAINT country_name_unique IF NOT EXISTS FOR (c:Country) REQUIRE c.name IS UNIQUE''')
     ```

2. **Node Key Constraints**
   - **Purpose**: Ensure that a set of properties uniquely identifies a node. This is a more general form of constraint when a combination of properties must be unique.
   - **Example**: Ensure that every `Industry` node must have a `gics` property.
   - **Cypher Query**:
     ```
     graph_utils.execute_query('''CREATE CONSTRAINT industry_gics_key IF NOT EXISTS FOR (i:Industry) REQUIRE i.gics IS NODE KEY''')
     ```
## Description Vector Index and Semantic Indexes for Node Disambiguation

## Overview
In this section, we explain the use of semantic indexing strategies, specifically vector and full-text indexes, to aid in node disambiguation within the knowledge graph. These indexing methods are essential for improving the accuracy and efficiency of queries, particularly when dealing with nodes that may have similar or alternate representations.

The main objective is to ensure that nodes with similar descriptive properties (such as company names, industry descriptions, or geographical locations) can be accurately identified and differentiated based on their context or semantic similarity. 

## **Description Vector Index**
A **vector index** is a powerful tool used to facilitate **similarity-based searches** in a graph database. By leveraging the vector representations (embeddings) of nodes, a vector index allows us to find nodes that are semantically similar to a given input. This is particularly useful for matching entities that have similar descriptions or context, even if they don’t share exact keywords or attributes.

### **How It Works**
In a vector index, each node can have a vector property that encodes its descriptive information. For example, an industry node could have an embedding (a vector) that represents the textual description of that industry. By creating a vector index on this property, the system can efficiently perform similarity searches, allowing us to query for other nodes that are semantically close to the given description.

- **Example Query**:
  The following Cypher query demonstrates the creation of a vector index for the `embedding` property on `Industry` nodes:

```
graph_utils.execute_query('''
CREATE VECTOR INDEX industry_description_index IF NOT EXISTS
FOR (i:Industry)
ON i.embedding
OPTIONS { indexConfig: {
    `vector.quantization.enabled`: false
}}''')
