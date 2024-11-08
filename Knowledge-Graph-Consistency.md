# Fact-Checking and Edge Addition to the Graph

In this section, we focus on systematically performing **consistency checking** for the edges that we intend to add to the graph, ensuring that each edge conforms to the **Principal Closed World Assumption (PCWA)**. The primary goal is to maintain the consistency and integrity of the graph as we expand it with new relationships.

## Overview

An edge is considered **consistent** with the current graph if there exists positive evidence (a pattern) in the graph that supports the edge. To achieve this, we utilize the **Graph Fact-Checking (GFCs) mining algorithm**, introduced in the paper [GFC Paper](https://github.com/001waiyan/GDRB). A fork of the repository is used to integrate the **FactChecker API**, which allows for automatic fact-checking of edges based on the graph structure.

### Steps for Fact-Checking:
1. **Pattern Generation**: The FactChecker API generates patterns (GFCs) for the given relation and the input graph.
2. **Edge Validation**: Each input edge is checked against the found patterns to determine whether it is consistent with the existing graph.

The GFC mining algorithm relies on the **Principal Closed World Assumption (PCWA)**, which asserts that if the graph contains an edge between two nodes, any missing edges with the same relation type are assumed to be false. For example, if the graph contains:
- (Apple)-[:COMPETES_WITH]->(Google)
- (Apple)-[:COMPETES_WITH]->(Samsung)

Then an edge such as (Apple)-[:COMPETES_WITH]->(Meta) is considered false.

## Fact-Checking and Edge Addition Algorithm

To ensure the graph remains consistent, the edges are grouped by the same **source node** and **relation type**. This grouping ensures that similar types of relationships are handled together, making the fact-checking process more efficient.

The process for adding edges is as follows:

1. **Grouping**: The edges are grouped by the same source node and relation type (e.g., all COMPETES_WITH edges for the Apple node).
2. **Duplicate Edges**: Groups containing duplicate edges are added directly to the graph, as they are likely consistent.
3. **Fact-Checking**: For the remaining groups, the **FactChecker API** is used to validate the edges.
4. **Pattern Matching**: If an edge matches at least one found pattern, it is added to the graph.
5. **No Matching Patterns**: If no patterns are found for the group, all edges in that group are added to the graph.

## FactChecker API

The **FactChecker API** is responsible for generating patterns (GFCs) based on the relation and graph structure. It checks each input edge against these patterns to determine if it is consistent with the existing data in the graph.

Key features of the FactChecker API:
- **Pattern Generation**: Generates patterns based on the graph's relations and input edges.
- **Edge Validation**: Validates the edges by comparing them to the generated patterns.
- **PCWA**: The algorithm assumes that any edge present in the graph with a given relation type implies that any missing edges with the same relation are false.

## Workflow

1. **Grouping Edges**: The edges are grouped based on their source node and relation type (e.g., COMPETES_WITH).
2. **Handling Duplicates**: Edges that are duplicates within their group are added to the graph without validation, assuming they are likely consistent.
3. **Fact-Checking with FactChecker API**: For the remaining groups, the FactChecker API is used to validate the edges against generated patterns. If an edge matches a pattern, it is added to the graph.
4. **Adding Validated Edges**: The validated edges are added to the Neo4j database, ensuring that the graph remains consistent and follows the PCWA.
5. **Updating the Graph**: After adding the valid edges, the graph is updated and any changes are written back to the relevant files.

## Conclusion

This process allows for efficient and systematic fact-checking and addition of new edges to the graph, ensuring that the graph remains consistent and accurate while adhering to the **Principal Closed World Assumption (PCWA)**. By leveraging the **FactChecker API** and **GFC mining algorithm**, we can maintain high-quality data integrity in the knowledge graph as it grows.

### Sample Validation Code
```
def fact_check_and_add(edges_to_add: tuple,
                       min_supp: float = 0.0001,
                       min_conf: float = 0.0001,
                       max_size: int = 2,
                       top_k: int = 10,
                       api_url: str = "http://localhost:8080/api/factchecker/check"):
    node_keys = extract_key_constraints()
    groups = defaultdict(list)
    for src_key_value, dst_key_value, src_label, dst_label, edge_label, properties in edges_to_add:
        groups[(src_key_value, src_label, dst_label, edge_label)].append((dst_key_value, properties))

    groups_without_dups = {}

    print("="*20 + "Adding groups with duplicates" + "="*20)
    for group, dst_properties in groups.items():
        uniq_dst_properties = dict(dst_properties)
        if len(uniq_dst_properties) == len(dst_properties):
            # no dups, add later
            groups_without_dups[group] = dst_properties
            continue
        print(f"Processing group: {group}")
        print(f"{len(dst_properties)} edges found in group.")
        print(f"Adding {len(uniq_dst_properties)} unique edges.")
        src_key_value, src_label, dst_label, edge_label = group
        add_group_edges(node_keys, src_key_value, src_label, dst_label, edge_label, uniq_dst_properties)
        print()

    all_patterns = defaultdict(set)
    with tempfile.TemporaryDirectory() as tmpdirname:
        relations = extract_relations()
        graph_nodes = extract_nodes(node_keys)
        graph_edges = extract_edges(node_keys, relations)
        ontology = extract_ontology(node_keys)

        graph_nodes_file = os.path.join(tmpdirname, "graph_nodes.tsv")
        graph_edges_file = os.path.join(tmpdirname, "graph_edges.tsv")
        graph_ontology_file = os.path.join(tmpdirname, "graph_ontology.tsv")
        input_edges_file = os.path.join(tmpdirname, "input_edges.tsv")

        write_tsv(graph_nodes_file, graph_nodes)
        write_tsv(graph_edges_file, graph_edges)
        write_tsv(graph_ontology_file, ontology)
        
        print("="*20 + "Adding groups without duplicates" + "="*20)
        for group in groups_without_dups:
            print(f"Processing group: {group}")
            src_key_value, src_label, dst_label, edge_label = group
            dst_properties = dict(groups_without_dups[group])
            print(f"{len(dst_properties)} edges found in group.")
            input_edges = []
            src_id = generate_id(src_key_value, src_label)
            for dst_key_value in dst_properties:
                dst_id = generate_id(dst_key_value, dst_label)
                input_edges.append((src_id, dst_id, edge_label))
            write_tsv(input_edges_file, input_edges)
            json_response = fact_check(graph_nodes_file,
                                       graph_edges_file,
                                       graph_ontology_file,
                                       input_edges_file,
                                       min_supp, min_conf, max_size, top_k, api_url)
            patterns = json_response['patterns']
            print(f"{len(patterns)} patterns found for group.")

            filtered_edges = []
            for edge in json_response['results']:
                dst_id = edge['dstId']
                if patterns and edge['hits'] == 0:
                    dst_key_value = id_to_value(dst_id)
                    dst_properties.pop(dst_key_value)
                else:
                    filtered_edges.append((src_id, dst_id, edge_label))
            
            print(f"Adding {len(dst_properties)} filtered edges.")
            
            if dst_properties:
                add_group_edges(node_keys, src_key_value, src_label, dst_label, edge_label, dst_properties)

            # update tsv file with added edges
            write_tsv(graph_edges_file, filtered_edges, append=True)

            all_patterns[(src_label, dst_label, edge_label)].update(map(Pattern, patterns))
            print()
    
    return all_patterns
```

# Interpretation of Mined Patterns

In this section, we explain the structure and functionality of the **Pattern** class, which is used to represent mined patterns from the graph. These patterns are crucial for validating the consistency of edges during the fact-checking process.

## Overview of the Pattern Class

The **Pattern** class is designed to encapsulate a mined pattern that consists of nodes, edges, support, and confidence values. The primary purpose of this class is to provide an easy way to represent, compare, and display patterns extracted from the knowledge graph. 

### Key Attributes

- **supp**: The support value of the pattern, representing the number of instances the pattern occurs in the graph.
- **conf**: The confidence value of the pattern, indicating the reliability of the pattern.
- **node_labels**: A tuple containing the labels of the two nodes involved in the pattern. The first label is the source node, and the second label is the destination node.
- **src_label**: The label of the source node (first node in the pattern).
- **dst_label**: The label of the destination node (second node in the pattern).
- **node_names**: A tuple of strings representing the names of the nodes, dynamically created by appending numbers (e.g., "Label1", "Label2").
- **edges**: A tuple of edges involved in the pattern. Each edge is represented by a tuple consisting of the source ID, destination ID, and edge label.

### Constructor Method (`__init__`)

The constructor initializes a **Pattern** object based on a given JSON object. The JSON structure contains the support, confidence, nodes, and edges that define the pattern. The constructor parses this data into appropriate attributes:

1. The `supp` and `conf` values are directly extracted from the JSON.
2. The `node_labels` tuple is created from the nodes in the pattern.
3. The `node_names` tuple is generated by appending an index to each node label.
4. The `edges` list is populated by iterating through the edges in the JSON and splitting multi-label edges (denoted by "&") into separate edge relationships.

### Comparison and Hashing Methods

- **`__eq__`**: This method allows for comparing two **Pattern** objects. Two patterns are considered equal if they have the same node labels and edges.
- **`__hash__`**: This method generates a hash value based on the node labels and edges, enabling efficient usage of **Pattern** objects in data structures like sets or dictionaries.

### String Representation (`__repr__`)

The `__repr__` method generates a human-readable string representation of the pattern. It formats the pattern as a series of edges, displaying the node names and edge labels in a readable form:

- The format of each edge is shown as `(Node1)-[:EdgeLabel]->(Node2)`, with node names and edge labels appropriately substituted.

### Example Representation
As an example, "Company A COMPETES_WITH Company B," would capture the relationships and conditions under which two companies are considered competitors. These patterns are used to determine whether the relationship "COMPETES_WITH" between two companies is consistent with existing data in the graph.
Based on the five conditions provided, the mined patterns can be represented as follows:

Condition 1: Both companies have their headquarters and operations in the same country (CountryX). This suggests they might be competing in the same market.
Pattern((Company1)-[:HEADQUARTERS_IN]->(CountryX),
        (Company1)-[:OPERATES_IN]->(CountryX),
        (Company2)-[:HEADQUARTERS_IN]->(CountryX),
        (Company2)-[:OPERATES_IN]->(CountryX))

Condition 2: Company A's headquarters and operations are in one country (CountryX), and Company B operates in another country (CountryY) where Company A also operates.
Pattern((Company1)-[:HEADQUARTERS_IN]->(CountryX),
        (Company1)-[:OPERATES_IN]->(CountryY),
        (Company2)-[:OPERATES_IN]->(CountryY))

Condition 3: Both companies are involved in the same industry (IndustryA), indicating they are competitors in that sector.
Pattern((Company1)-[:IS_INVOLVED_IN]->(IndustryA),
        (Company2)-[:IS_INVOLVED_IN]->(IndustryA))


Condition 4: Company A operates in a country (CountryX) where Company B has its headquarters and also operates. This indicates that both companies are active in the same market.
Pattern((Company1)-[:OPERATES_IN]->(CountryX),
        (Company2)-[:HEADQUARTERS_IN]->(CountryX),
        (Company2)-[:OPERATES_IN]->(CountryX))

Condition 5: Both companies operate in the same country (CountryX), which may mean they are competing for market share in that region.
Pattern((Company1)-[:OPERATES_IN]->(CountryX),
        (Company2)-[:OPERATES_IN]->(CountryX))

Essentially, these mined patterns help identify potential competition based on location and industry overlap. The patterns also indicate that companies may compete in global markets (if they operate in the same countries) or in specialized industries (even across countries).