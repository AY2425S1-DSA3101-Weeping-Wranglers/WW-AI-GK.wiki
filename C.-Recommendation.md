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
We ensured entity Disambiguation using semantic indexes. This allows the graph to recognize 



