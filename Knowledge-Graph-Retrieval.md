# Knowledge Graph Querying and Visualization Engine

## Overview
The graph query engine enables end-users to efficiently search and retrieve information from the knowledge graph in Neo4j Aura.

## Purpose
Querying and visualization tools simplify the exploration of complex relationships within the knowledge graph, allowing for intuitive data analysis and presentation.

## Supported Query Types
- **Entity-Based Queries**: Retrieve details about specific entities, such as a particular company or country.
- **Relationship-Based Queries**: Identify relationships between entities, such as supply chains or industry connections.
- **Complex Queries**: Combine multiple criteria for advanced insights and cross-entity relationships.

## Query Language
The query engine supports **Cypher**, Neo4j’s native query language, allowing detailed, high-performance queries.

## Tools Used

- **Neo4j Aura**: A fully managed, cloud-hosted version of Neo4j. Neo4j Aura offers high availability and secure, scalable infrastructure for running graph databases. It enables Cypher queries to run seamlessly in the cloud without managing servers, making it easy to leverage graph capabilities at scale.AuraDB automatically creates indexes on frequently queried properties, which can be confirmed or further customized to improve query performance.

- **NeoDash**: A dashboard builder tool specifically designed for Neo4j data. NeoDash provides customizable dashboards and interactive visualizations, allowing users to explore graph data intuitively. Users can define custom views, apply filters, and save visualizations to create insightful presentations of the knowledge graph.

## Getting Started with Cypher Queries on Neo4j Aura and NeoDash 

1. **Connect to Neo4j Aura**:
   - Use the `neo4j+s` protocol for encrypted full secure connections.
   - Provide the Aura database’s URI, username, and password for authentication.
   
2. **Run Cypher Queries**:
   - Once connected, execute any Cypher queries to retrieve, update, or analyze graph data.
   - Common use cases include finding relationships between entities, aggregating data, and exploring paths.

3. **Visualize with NeoDash**:
   - NeoDash, a visualization tool for Neo4j data, can be connected to Aura for dashboard creation.
   - NeoDash uses Cypher queries to display data in various formats, such as graphs and charts.

## Example Cypher Query on Neo4j AuraDB
If you would like to uncover hidden patterns by revealing insights with Cypher queries and graph algorithms for your connected data, you can run a few sample queries.

- **You would like to check if your DB on the instance created is loading properly.**
```// Return all nodes and their relationships
MATCH (n)-[r]->(m) 
RETURN n, r, m;
```

## Example Cypher Query on NeoDash
Below are sample queries for gathering all queries that can be run on AuraDB and retrieving various insights from the knowledge graph to build an interactive dashboard with tables, graphs, bar charts, line charts, maps and more.

- **What are the companies in the Machinery Industry?**
```
// Example Cypher query on Neo4j Aura to retrieve companies in an industry
MATCH (i:Industry {name: 'Industrial Machinery'}) <-[:IS_INVOLVED_IN]- (c:Company)
RETURN c
```

- **Which are the countries with a corporate tax rate higher than 20%?**
```
// Cypher query to find countries with a corporate tax rate above 20%
MATCH (c:Country) 
WHERE c.corporate_tax_rate > 20 
RETURN c
```

- **Which sectors include industries competing in Renewable Energy?**
```
// Query to retrieve sectors with industries in Renewable Energy
MATCH (s:Sector)<-[:PART_OF]-(i:Industry {name: 'Renewable Energy'}) 
RETURN s
```