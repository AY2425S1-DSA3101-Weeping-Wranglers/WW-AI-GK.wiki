## First step
### Objective
The objective is to build a foundation of this project. We need to define a goal and provide a solution i.e. a model to our problem.
### Details
The objective is to make investment research easy to understand to investors and provide insights to them so that they will not be lost in the sea of information. The solution we proposed is to use a knowledge based on Neo4j. This is because in order to invest, we need to incorporate lots of information and a knowledge graph is best at linking all these information together.

## Second step
### Objective
This step is about collecting sufficient data for our model and process the data.
### Details
The data we decided to use is [NASDAQ](https://www.nasdaq.com/). We use this because it is sufficiently large with a focus on big promising companies, so the data it includes is sufficient for us to achieve our goal. 

To process the data, we need to extract the "useful" parts from the data and find a relation between these parts. First, we find the largest 40 companies from the NASDAQ dataset and only focus on those, because otherwise there will be too many data to consider(3000 companies). Second, we use entity extraction techniques to classify key entities and relationships within the texts, like what is "tesla", and what is the relation between "tesla" and "Elon Musk".
### Optional
Different methods give us different accuracy when extracting entities. We have explored different models like Spacy, NLTK and Diffbot API and find that Diffbot API is the most accurate in doing this task.

We also used entity resolution, which is to map different names of the same entity to a same name. For example, mapping "Apple" and "Apple Inc." to the company Apple. Entity resolution ensures data quality and accuracy within our system and makes our model more accurate.

## Third step
### Objective
Build a robust, scalable and consistent knowledge graph that can answer important business questions.
### Details
First, we design a graph data model representing the concepts and relationships and load the extracted entities and relations into a JSON schema to organize them in a structured format. Then we ensure that the node and relationship labels adhere strictly to the graph data model. Lastly, we ensure data integrity using schema constraints
### Optional
We ensured entity disambiguation using semantic indexes. This allows the graph to recognize different inputs regardless of its different names. For example, 'United States' has aliases like 'America' and 'USA’. By doing this, we can accurately and efficiently match entities in various contexts.

## Fourth step
### Objective
Consistency checking for relationships in our graph.
### Details
When we add a new node to our graph, we need to make sure that it is consistent with our existing graph. For example, if A and B are allies, B and C are allies, then we can safely say that A and C are allies. To achieve this, we use GFC mining algorithm, this ensures that only robust patterns are used for validation.

## Miscellaneous
Everything in this part is optional, they make our project better.
### Scaling up ER Extraction Pipeline
If we have large amount of data, we split the data into multiple places e.g. Amazon S3, then we can use a computer to process them at the same time (Spark DataFrame API does the trick). When we want to extract data, instead of extracting one by one, we extract multiple at the same time. We also record the frequent requests so we can output them directly instead of extracting the same information again. When there is more data to process, we allocate more resources, and vice versa. This can be easily done using Spark API with YARN.
### Knowledge Graph retrieval and visualization
To achieve this, we use NeoDash. This is a powerful tool for exploring complex relationships driven by Cypher queries. With this tool, we can analyze our data in one unified view of plots. It also allows us to rapidly analyze post-batch updates, enabling quick identification of key changes.
### Chatbot
Our chatbot leverages OpenAI's ChatGPT and pyvis and interpret natural language inputs, convert them into Cypher queries, and display the results in tables and customized graph. This is helpful to amateurs who are not familiar with cypher language or Neo4j.







