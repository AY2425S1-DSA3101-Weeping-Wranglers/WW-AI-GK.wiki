Welcome to the WW-AI-GK wiki! Here you can find more information on our overall project workflow and technical implementation of the various component modules, together with the overall insights gained, lessons learned, and thoughtful reflections.

## Datasets

Our knowledge graph makes use of the following datasets:

- **SEC 10-K Filings**: https://sec-api.io/resources/extract-textual-data-from-edgar-10-k-filings-using-python
  URLs of the top 40 NASDAQ companies were written to NASDAQ_10-K_urls.xlsx through referencing their CIK numbers, which were then used to extract 10-K filings using the SEC-API. The Form 1 and Form 7 sections were stored in a mySQL database and exported to sqlite3 file for persistent storage.
- **Wikipedia Articles** Using the yahooquery library, the official websites of companies are retrieved and used to find their related Wikipedia pages, extracting relevant information using Beautiful Soup's HTML parser.
- **M49 Codes**: https://unstats.un.org/unsd/methodology/m49/overview/
  Standardised region and country codes by The United Nations Statistics Division. These are used to augment our knowledge graph with country and region nodes, and the IS_IN relationships between them.
- **Country Aliases**: https://www.kaggle.com/datasets/wbdill/country-aliaseslist-of-alternative-country-names
  Dataset of variations of country names, used for entity disambiguation for country nodes.
- **Corporate Tax Rates**: https://taxfoundation.org/data/all/global/corporate-tax-rates-by-country-2023/
  Annual corporate tax rates of countries around the world, collated by The Tax Foundation.
- **World Bank Open Data**: https://data.worldbank.org/
  Global development data used to add statistics, such as population, GDP, and political stability, to country nodes.
- **Global Industry Classification Standards (GICS)**: https://github.com/bautheac/GICS
  A standardised hierarchical industry classification system used to augment our knowledge graph with industry nodes.

More information on them can be found in the **Data Extraction** and **Data Dictionary** Wiki articles.

## Subtask 1: Entity and Relationship Extraction

The **Diffbot Natural Language API** serves as the cornerstone of our entity extraction process. Released in September 2020, this API specializes in automatically building knowledge graphs from text through sophisticated natural language processing techniques. The API's capabilities are particularly powerful for our use case because it distinguishes between 69 different entity types, allowing us to capture the full complexity of corporate structures and relationships. Each entity receives a salience score that measures its relevance to the analyzed text, helping us prioritize the most significant information. These are then loaded into a JSON schema to organise them in a structured format.

Entity resolution can be performed during this stage via **the ReFiNED Transformer**, which links entity mentions in documents to their corresponding Wikidata entries from a database of over 30 million entities, or during knowledge graph construction by using **vector indexes** to disambiguate entities whose vectors have high pairwise similarity scores.

To scale up our ER Extraction Pipeline, we can build a distributed processing architecture that begins with **data ingestion into distributed storage systems** through the Hadoop Distributed File System or Amazon S3. These systems provide redundancy and fault tolerance for our large-scale unstructured data. We process this data using the **Spark DataFrame API**, which distributes aggregation tasks across multiple worker nodes for parallel processing.
We **batch our API requests** to minimize network overhead and maintain a **caching system** for frequently accessed nodes and queries.
To achieve effective resource management, we **integrate our Spark API with YARN**, which dynamically allocates resources based on current workload demands. Data can also be **partitioned**, segmenting information by company, region, and industry to ensure balanced workload distribution.

More information on our pipeline can be found in the Wiki articles on **Entity and Relationship Extraction, Entity Resolution,** and **Scalability of ER Extraction**.

## Subtask 2: Knowledge Graph Construction and Verification
Our task was to build a robust, scalable and consistent knowledge graph that can answer important business questions.

We designed a graph data model representing the concepts and relationships from the ECM data, including the nodes Company, Country, Industry, Region, and Sector, and relationships between them, such as COMPETES_WITH and SUPPLIES_TO.

Our ontology management system has the following key features: 

- Standardised Labels: Ensuring that the node and relationship labels adhere strictly to the graph data model,
- Schema Enforcement: Ensuring data integrity using schema constraints, and 
- Entity Disambiguation using semantic indexes.

We also perform automated consistency checking for relationships in our graph. Patterns are extracted from the graph using the GFC Mining Algorithm which allows us to set minimum support and confidence thresholds, ensuring that only robust patterns are used for validation.

We follow a structured process for verifying consistency in three main steps.

- First, we add extracted edges that have duplicates, under the assumption that duplicated edges are more likely to be consistent and reliable.

- Next, for the remaining edges, we extract patterns from the graph using the GFC Mining Algorithm.

- Finally, edges are added only if they are supported by these patterns, reinforcing logical consistency in the graph.

We provide 2 products for Knowledge Graph retrieval and visualization:
1. The **NeoDash Dashboard** is invaluable for efficient database operations and rapid analysis post-batch updates, enabling quick identification of key changes, tracking essential information, and providing a clear view of data health—all critical for maintaining an accurate knowledge graph.

2. The **Cypher Generation Chatbot** leverages OpenAI's ChatGPT and pyvis library to provide an interactive interface to assist users in querying and visualizing graph data stored in a NEO4J database like ours. The chatbot can interpret natural language inputs, convert them into Cypher queries,
and display the results in tables and customized graph, making it easier to interact with complex graph databases. This app target users who are not familiar with Cypher and Neo4j languages, and aims to help them perform business intelligence and data analysis tasks quickly and efficiently.

More information on these can be found in their respective **Knowledge Graph** wiki articles.
