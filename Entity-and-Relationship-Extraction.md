This section covers exploration of the extracted datasets, and the implementation of various Named Entity Recognition (NER) and Relationship Extraction models to extract key entities and relationships respectively, with a discussion of their strengths and limitations.

# Named Entity Recognition Model
We evaluated the performance of three models (NLTK, spaCy, and Diffbot) in identifying entities from sample of Tesla's 10-K filling.
## Model Deployment
### 1. NLTK
NLTK is a comprehensive, open-source Python library for natural language processing (NLP) tasks. It Includes a variety of NLP corpora, lexical resources, and pretrained models.
* Strengths:
Very customizable and modular, ideal for creating custom NLP workflows.
Provides many language resources, like WordNet and Gutenberg corpus.
* Weaknesses:
Lack of advanced, pretrained entity recognition or relationship extraction models, requiring users to build and train custom models for specific tasks.

code:
```
'''
nltk.download('punkt')
nltk.download('punkt_tab')
nltk.download('averaged_perceptron_tagger_eng')
nltk.download('maxent_ne_chunker_tab')
nltk.download('words')
''' 
nltk_name=[]
nltk_label=[]
for sent in nltk.sent_tokenize(tsla_item1):
  for chunk in nltk.ne_chunk(nltk.pos_tag(nltk.word_tokenize(sent))):
     if hasattr(chunk, 'label'):
      entity_name = ' '.join(c[0] for c in chunk)
      entity_label = chunk.label()
      nltk_name.append(entity_name)
      nltk_label.append(entity_label)
      if entity_name == 'Tesla':
        print(entity_label, entity_name)
```
### 2. Spacy
Spacy is an industrial-grade NLP library designed for fast processing and high performance, frequently used for real-world NLP applications. It comes with a  models pretrained model(en_core_sm) that improve accuracy for tasks like entity recognition.
* Strengths:
High-speed processing and efficient memory usage.
High accuracy out of the box, especially with its transformer-based models.
Supports fine-tuning and custom pipelines, making it adaptable for domain-specific data.
* Weaknesses:
Limited to languages for which models are available.
Some components, like fine-tuning, may require a good understanding of NLP to use effectively

code:
```
nlp = spacy.load('en_core_web_sm')
nlp.disable_pipe("parser")
nlp.enable_pipe("senter")
# load data
doc = nlp(tsla_item1)
Spacy_name=[]
Spacy_label=[]
# collect unique labels
unique_labels = {}
for ent in doc.ents:
    if ent.label_ not in unique_labels.keys():
        unique_labels[ent.label_] = []
    unique_labels[ent.label_].append((ent.text, ent.start_char, ent.end_char))
    Spacy_name.append(ent.text)
    Spacy_label.append(ent.label_)
    if ent.text == 'Tesla':
        print(ent.text, ent.label_)
```
### 3. Diffbot
Diffbot is a web-based, automated data extraction tool. It is primarily used for extracting structured data from unstructured web pages, such as news articles, blogs, and product listings. It can also be used to recognizing and extracting information from text.
* Strengths:
No training or tuning required, making it easy to deploy quickly.
Accurate in common entity extraction and relationship identification for general web content.
* Weaknesses:
Limited customization for specialized or domain-specific data, as models are not modifiable.

code:
```
def get_request(payload):
  res = requests.post("https://{}/v1/?fields={}&token={}".format(HOST, FIELDS, TOKEN), json=payload)
  ret = None
  try:
    ret = res.json()
  except:
    print("Bad response: " + res.text)
    print(res.status_code)
    print(res.headers)
  return ret

res = get_request({
    "content": tsla_item1,
    "lang": "en",
    "format": "plain text with title",
})
print (res)
```
## Model Evaluation
In NER, Precision is considered the most crucial metric. A certain entity may appear many times in a document, so there are many possibilities for the model’s recognition of it. The precision measures the proportion of labels that the model correctly identifies out of all labels it labeled for a certain entity. 

Let's take Tesla as an example：
* In NLTK, total identifying counts 19. ('GPE', 7),('PERSON', 7),('ORGANIZATION', 5), precision = 0.368
* In Spacy, total identifying counts 20. ('ORG', 18),('NORP', 2), precision = 0.9
* In Diffbot, it come with built-in confidence,Tesla is identified a organization with 0.9999672 confidence

GPE: Geopolitical; ORG: Organization; NORP: Nationalities, Religious, or Political Groups

Evaluation function code:
```
def count(name, label):
    name_counts = {}
    for n, l in zip(name, label):
        if n in name_counts:
            name_counts[n] += 1
        else:
            name_counts[n] = 1
    return name_counts

def transfer_dic(name, label):
    name_label_counts = {}
    for n, l in zip(name, label):
        key = (n, l) 
        if key in name_label_counts:
            name_label_counts[key] += 1
        else:
            name_label_counts[key] = 1
    return name_label_counts

# output first the total appearing counts and the respective counts of each label
def check_name(name, label, target_name):
    if target_name not in name:
        return "no target_name"
    name_counts=count(name, label)
    name_label_counts=transfer_dic(name, label)
    print("total counts "+ str(name_counts[target_name]))
    for i in name_label_counts:
        if i[0]==target_name:
            print((i[1],name_label_counts[i]))

# return a dictionary containg the key of name and the label with highest appearing ratio. {name:(label,ratio)}
def get_NER(name, label,entity = None):
    res={}
    name_counts=count(name, label)
    name_label_counts=transfer_dic(name, label)
    for i in list(set(name)):
        for j in name_label_counts:
            if j[0]==i:
                ratio=name_label_counts[j]/name_counts[i]
                if j[0] in res:
                    if ratio>res[j[0]][1]:
                        res[j[0]]=(j[1],ratio)
                else:
                    res[j[0]]=(j[1],ratio)
    if entity != None:
        return res.get(entity,'not found')
    
    return res

#Returns all names identified as the entity
def highest_label(name, label):
    res={}
    NER=get_NER(name, label)
    for i in NER:
        if NER[i][0] in res:
            res[NER[i][0]].append(i)
        else:
            res[NER[i][0]]=[i,]
    return res
```
# Entity-Relationship Extraction Pipeline for a NASDAQ Knowledge Graph
This pipeline aims to construct a Knowledge Graph (KG) for NASDAQ-listed companies by extracting entities and relationships from diverse sources (e.g., financial filings and public data sources like Wikipedia). It uses entity and relationship extraction to populate nodes and edges, creating a structured view of company profiles, their industries, products, geographic presence, and inter-company relationships (e.g., competitors, partners, subsidiaries).

## Pipeline Overview


### 1. API Data Collection
A request is made to Diffbot's Natural Language API, which fetches the necessary data for entity and relationship extraction.

```
from getpass import getpass
import requests

TOKEN = getpass('Enter token: ')
FIELDS = "entities,facts"
HOST = "nl.diffbot.com"

def get_request(payload):
  res = requests.post(f"https://{HOST}/v1/?fields={FIELDS}&token={TOKEN}", json=payload)
  try:
    return res.json()
  except:
    print("Bad response:", res.text)
    return None
```

### 2. Entity Extraction
The `extract_entities` function identifies key entities within the response data, classifying them based on labels such as "company," "industry," or "country."

```
import pandas as pd

def extract_entities(res):
    ents = pd.DataFrame.from_dict(res["entities"])
    if not ents.empty:
        salient_ents = ents[ents["salience"] > 0.5]
        salient_ents["Labels"] = None
        for i, row in salient_ents.iterrows():
            names = [ent_type["name"] for ent_type in row['allTypes']]
            if "organization" in names:
                salient_ents.at[i, "Labels"] = 'company'
                elif ("field of work" in names)  or ("industry" in names) or ("industry" in row['name']):
                    salient_ents.loc[i,'Labels'] = 'industry'
                elif "country" in names:
                    salient_ents.loc[i,'Labels'] = 'country'
                elif "location" in names:
                    salient_ents.loc[i,'Labels'] = 'location'
                elif "product" in names:
                    salient_ents.loc[i,'Labels'] = 'product'
                else:
                    salient_ents.loc[i,'Labels'] = row['allTypes'][0]['name']
        fin_ents = salient_ents[['name','salience','Labels']]
        return fin_ents
    return ents
```

### 3. Relationship Extraction
The `extract_relationships` function identifies relationships among entities, capturing details like the associated entities, properties, and any supporting textual evidence.

```
def extract_relationships(res):
    rels =  pd.DataFrame.from_dict(res["facts"])
    if not rels.empty:
        for i, row in rels.iterrows():
            rels.loc[i,"entity"] = row["entity"]["name"]
            rels.loc[i,"property"] = row["property"]["name"]
            rels.loc[i,"value"] = row["value"]["name"]
            if row["evidence"] != []:
                rels.loc[i,"evidence"] = row["evidence"][0].get("passage",None)
        fin_rels = rels[['entity','property','value','evidence']]
        return fin_rels
    return rels
```

### 4. JSON Schema Generation
A JSON schema is defined to organize entities and relationships in a structured format, to facilitate knowledge graph construction via Cypher Query language.

```

def create_json_schema():
    json_schema = {
        "nodes":{
            "Company":[
                # company nodes here
            ],
            "Country":[
                # country nodes here
            ],
            "Industry":[
                # industry nodes here
            ],
            "Region":[
                # region nodes here
            ],

            "Product":[
                # product nodes here
            ]
        },
        
        "relationships":{
            "PARTNERS_WITH":[
                # (COMPANY cid1)-[:PARTNERS_WITH]->(COMPANY cid2)
            ],
            "COMPETES_WITH":[
                # (COMPANY cid1)-[:COMPETES_WITH]->(COMPANY cid2)
            ],
            "SUBSIDIARY_OF":[
                # (COMPANY cid1)-[:SUBSIDIARY_OF]->(COMPANY cid2)
            ],

            "HEADQUARTERS_IN":[
                # (COMPANY cid)-[:HEADQUARTERS_IN]->(COUNTRY ctyid)
            ],

            "OPERATES_IN_COUNTRY":[
                # (COMPANY cid)-[:OPERATES_IN_COUNTRY]->(COUNTRY ctyid)
            ],

            "IS_INVOLVED_IN":[
                # (COMPANY cid)-[:IS_INVOLVED_IN]->(INDUSTRY iid)
            ],

            "IS_IN":[
                # (COUNTRY ctyid)-[:IS_IN]->(REGION rid)
            ],

            "OPERATES_IN_REGION":[
                # (COMPANY cid)-[:OPERATES_IN_REGION]->(REGION rid)
            ],

            "PRODUCES":[
                # (COMPANY cid)-[:PRODUCES]->(PRODUCT)
            ]
    }}

return json_schema
```

### Entity Node & Relationship Edge Creation Functions
Each entity type (e.g., company, country) and relationship type has a dedicated function for adding structured entries to the JSON schema. The functions `city_to_country` and `country_to_continent` help to map the locations of company buildings to their respective countries and regions respectively.

```
def create_company_node(name,ticker_code = None,founded_year = None):
    c_node = {}

    c_node["name"] = name

    if ticker_code is None:
        c_node["ticker_code"] = get_company_ticker(name)
    else:
        c_node["ticker_code"] = ticker_code
    c_node["founded_year"] = founded_year

    return c_node

def city_to_country(city):
    response = requests.request("GET", f"https://www.geonames.org/search.html?q={city}&country=")
    country_raw = re.findall("/countries.*\\.html", response.text)
    if len(country_raw) != 0:
        country_pred = country_raw[0].strip(".html").split("/")[-1]
        country = country_pred.replace('-',' ').title()
        return country
    else:
        return "Not Found"

def country_to_continent(country_name):
    country_alpha2 = pc.country_name_to_country_alpha2(country_name)
    country_continent_code = pc.country_alpha2_to_continent_code(country_alpha2)
    country_continent_name = pc.convert_continent_code_to_continent_name(country_continent_code)
    return country_continent_name

def create_country_node(name,iso3=None,iso2=None, population = None, gdp = None, corporate_tax_rate = None, is_city = False):
    cnty_node = {}
    
    if is_city:
        cnty_node["source_city"] = name
        name = city_to_country(name)
    cnty_node["name"] = name
    try:
        cnty_node["iso2"] = pc.country_name_to_country_alpha2(name)
        cnty_node["iso3"] = pc.country_name_to_country_alpha3(name)
    except KeyError:
        print(f"{cnty_node["name"]} could not be mapped to iso code")
    
    cnty_node["population"] = random.randint(5,1400) #in millions
    cnty_node["gdp"] = random.randint(1,20000) #in billions
    cnty_node["corporate_tax_rate"] = random.randint(10,50)

    return cnty_node

def create_region_node(cnty_node):
    reg_node = {}
    if cnty_node.get("iso2",None) is None:
        reg_node["name"] = "Not Found"
    else:
        reg_node["name"] = pc.country_alpha2_to_continent_code(cnty_node["iso2"])

    reg_node["m49"] = None
    return reg_node

def create_industry_node(name,SIC_code = None, industry_group = None, subindustry_desc = None, primary_activity= None):
    ind_node = {}
    ind_node["name"] = name
    ind_node["SIC_code"] = SIC_code
    ind_node["industry_group"] = industry_group
    ind_node["subindustry_desc"] = subindustry_desc
    ind_node["primary_activity"] = primary_activity
    return ind_node

def create_product_node(name):
    pdt_node = {}
    pdt_node["name"] = name
    return pdt_node

def create_hq_rel(c_node, cnty_node):
    hq_rel = {}
    hq_rel["company_name"] = c_node["name"]
    hq_rel["country_name"] = cnty_node["name"]

    return hq_rel

def create_operates_in_country_rel(c_node, cnty_node):
    oic_rel = {}
    oic_rel["company_name"] = c_node["name"]
    oic_rel["country_name"] = cnty_node["name"]
    oic_rel["net sales"] = random.randint(-30000000,30000000)
    oic_rel["headcount"] = random.randint(1,10000)

    return oic_rel

def create_operates_in_region_rel(c_node, reg_node):
    oir_rel = {}
    oir_rel["company_name"] = c_node["name"]
    oir_rel["region_name"] = reg_node["name"]
    oir_rel["net sales"] = random.randint(-30000000,30000000)
    oir_rel["headcount"] = random.randint(100,1000000)

    return oir_rel

def create_is_in_rel(cnty_node, reg_node):
    is_in_rel = {}
    is_in_rel["country_name"] = cnty_node["name"]
    is_in_rel["region_name"] = reg_node["name"]

    return is_in_rel


#partners, competitors, subsidiaries 
def create_company_company_rel(c_node1, c_node2, type = None):
    c_c_rel = {}
    c_c_rel["company_name_1"] = c_node1["name"]
    c_c_rel["company_name_2"] = c_node2["name"]
    c_c_rel["type"] = type

    return c_c_rel

def create_in_industry_rel(c_node, ind_node):
    c_ind_rel = {}
    c_ind_rel["company_name"] = c_node["name"]
    c_ind_rel["industry_name"] = ind_node["name"]
    return c_ind_rel

def create_produces_rel(c_node, pdt_node):
    c_pdt_rel = {}
    c_pdt_rel["company_name"] = c_node["name"]
    c_pdt_rel["product_name"] = pdt_node["name"]

    return c_pdt_rel
```

### SEC and Wikipedia ER Extraction Pipelines
Entity-Relationship extraction pipelines are created for processing Items 1 and 7 of SEC 10-K forms, as well as the Wikipedia articles of respective companies through their stock ticker codes.

```
def wikipedia_ner_rel_pipeline(ticker):
    company_name = get_company_name(ticker)
    article = get_wikipedia_article(company_name)
    if article is None:
        return (None,None)
    res = get_request({
    "content": article,
    "lang": "en",
    "format": "plain text with title",
    })
    ents, rels = None, None
    try:
        ents = extract_entites(res)
        rels = extract_relationships(res)
    except:
        print("Rate Limit Exceeded. Natural Language API allows only 500 calls a month.")
        print(res)
        return (None, None)
    
    pd.options.display.max_columns = None
    pd.set_option('display.width', 3000)
    
    return (ents, rels)

def sec_10k_ner_rel_pipeline(ticker):
    dbpath = 'ecmdatabase.db'
    con = sqlite3.connect(f"file:{dbpath}?mode=ro", uri=True)
    with con:
        result = con.execute(f"SELECT * from companies WHERE stock_symbol = '{ticker}';")
        records = result.fetchall()
        if records == []:
            print(f"no records of company ticker {ticker} found in database.")
            return (None,None)
        company_name = records[0][1]
        item1 = records[0][2].replace('\n', '')
        item7 = records[0][3].replace('\n', '')
    item1_res = get_request({
    "content": item1,
    "lang": "en",
    "format": "plain text",
    })
    item7_res = get_request({
    "content": item7,
    "lang": "en",
    "format": "plain text",
    })

    try:
        item1_ents, item1_rels = extract_entites(item1_res), extract_relationships(item1_res)
        item7_ents, item7_rels = extract_entites(item7_res), extract_relationships(item7_res)
    except:
        print("Rate Limit Exceeded. Natural Language API allows only 500 calls a month.")
        print(item1_res)
        return (None, None)

    ents = pd.concat([item1_ents,item7_ents],axis = 0)
    rels = pd.concat([item1_rels,item7_rels],axis = 0)

    return (ents,rels)
```

### Schema Population
The `generate_json_schema` function populates the JSON schema by retrieving SEC and Wikipedia data for each company and invoking entity and relationship extraction. The `offset` argument can be used to skip generating entities and relationships for companies that have already been processed before.

```
def generate_json_schema(json, offset = 0):
    dbpath = 'ecmdatabase.db'
    con = sqlite3.connect(f"file:{dbpath}?mode=ro", uri=True)

    def fill_entities(ents, c_name):
        if ents is None:
            return None
        
        for _,ent in ents.iterrows():
            if ent["Labels"] =='company' and ent["name"] != c_name:
                ticker = get_company_ticker(ent["name"])
                json["nodes"]["Company"].append(create_company_node(ent["name"],ticker))
            elif ent["Labels"] == 'industry':
                json["nodes"]["Industry"].append(create_industry_node(ent["name"]))
            elif ent["Labels"] == 'country':
                json["nodes"]["Country"].append(create_country_node(ent["name"]))
            elif ent["Labels"] == 'location':
                json["nodes"]["Country"].append(create_country_node(ent["name"], is_city = True))
            elif ent["Labels"] == 'product':
                json["nodes"]["Product"].append(create_product_node(ent["name"]))

        for cnty_node in json["nodes"]["Country"]:
            reg_node = create_region_node(cnty_node)
            json["nodes"]["Region"].append(reg_node)
            json["relationships"]["IS_IN"].append(create_is_in_rel(cnty_node,reg_node))
    
    def fill_relationships(rels):
        if rels is None:
            return None
        
        for _, rel in rels.iterrows():
            if rel["property"] == "headquarters":
                c_node = create_company_node(rel["entity"])
                hq_node = create_country_node(rel["value"], is_city = True)
                hq_rel = create_hq_rel(c_node, hq_node)
                json["relationships"]["HEADQUARTERS_IN"].append(hq_rel)
            elif rel["property"] == "organization locations":
                c_node = create_company_node(rel["entity"])
                loc_node = create_country_node(rel["value"],is_city = True)
                loc_rel = create_operates_in_country_rel(c_node, loc_node)
                json["relationships"]["OPERATES_IN_COUNTRY"].append(loc_rel)
            elif rel["property"] == "industry":
                c_node = create_company_node(rel["entity"])
                ind_node = create_industry_node(rel["value"])
                works_rel = create_in_industry_rel(c_node, ind_node)
                json["relationships"]["IS_INVOLVED_IN"].append(works_rel)
            elif rel["property"] == "product type":
                c_node = create_company_node(rel["entity"])
                pdt_node = create_product_node(rel["value"])
                produces_rel = create_produces_rel(c_node,pdt_node)
                json["relationships"]["PRODUCES"].append(produces_rel)

            elif rel["property"] == "competitors":
                c_node_1 = create_company_node(rel["entity"])
                c_node_2 = create_company_node(rel["value"])
                cc_rel = create_company_company_rel(c_node_1,c_node_2)
                json["relationships"]["COMPETES_WITH"].append(cc_rel)
            elif rel["property"] == "suppliers":
                c_node_1 = create_company_node(rel["entity"])
                c_node_2 = create_company_node(rel["value"])
                cc_rel = create_company_company_rel(c_node_1,c_node_2, "suppliers")
                json["relationships"]["PARTNERS_WITH"].append(cc_rel)
            elif rel["property"] == "subsidiary":
                c_node_1 = create_company_node(rel["entity"])
                c_node_2 = create_company_node(rel["value"])
                cc_rel = create_company_company_rel(c_node_2, c_node_1, "subsidiary")
                json["relationships"]["SUBSIDIARY_OF"].append(cc_rel)
    with con:
        result = con.execute(f"SELECT name, stock_symbol from companies ORDER BY name LIMIT 10 OFFSET {offset};")
        records = result.fetchall()
        for record in records:
            company_name = record[0]
            stock_code = record[1]

            print(f'Processing {company_name} with stock code {stock_code}')
            
            c_node = create_company_node(company_name,stock_code)
            json["nodes"]["Company"].append(c_node)

            sec_10k_ents, sec_10k_rels = sec_10k_ner_rel_pipeline(stock_code)
            wiki_ents, wiki_rels = wikipedia_ner_rel_pipeline(stock_code)

            fill_entities(sec_10k_ents,company_name)
            fill_entities(wiki_ents,company_name)
            fill_relationships(sec_10k_rels)
            fill_relationships(wiki_rels)
    
    return json

```
### Running the Pipeline and Outputting the Knowledge Graph Schema
The following code generates the Knowledge Graph JSON schema and saves it to a file.

```
import json

empty_schema = create_json_schema()
kg_json = generate_json_schema(empty_schema, offset=0)

with open('nasdaq_kg_schema.json', 'w') as f:
    json.dump(kg_json, f)
    print("Schema generated successfully!")
```
## Running the Pipeline
1. On your computer, launch Command Prompt and run the following command:
```
docker run -t -i ghcr.io/ardentaegis17/main-a-er-extraction:latest
```

2. When prompted, enter your Diffbot API key. The schema will be generated - this takes around 30 minutes.
3. Once complete, run the following command to obtain the container ID holding the output JSON file:

```
docker ps -q -l
```
4. Copy the output JSON file from the container to your computer's desktop with the following command:
```
docker cp [CONTAINER_ID]:/app/nasdaq_kg_schema.json C:\Users\[USERNAME]\Desktop
```

5. View extracted entities and relationships!