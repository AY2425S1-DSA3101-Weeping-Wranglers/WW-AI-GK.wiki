# Introduction
## Entity Resolution
Entity Resolution (ER) is the process of identifying, matching, and linking records that refer to the same real-world entity across or within datasets. For example, if I have "NUS" in my dataset, and I also have "National University of Singapore" in my dataset, entity resolution aims to recognize both as the same organization.

## ReFinED transformer
Our approach is to use the ReFinED transformer from [This repo](https://github.com/ardentaegis17/ReFinED). ReFinED is an entity linking system which links entity mentions in documents to their corresponding entities in Wikipedia or Wikidata (over 30M entities). The combination of accuracy, speed, and scalability of ReFinED means the system is capable of being deployed to extract entities from web-scale datasets with higher accuracy and an order of magnitude lower cost than existing approaches. This means that compared to other libraries like spacy, we can classify entities to a higher precision.

### Example
The sentence "England qualified for the 1970 FIFA World Cup in Mexico as reigning champions.", ReFinED predicts "England" → {national football team} and "Mexico" → {country}; while spaCy maps both "England" and "Mexico" → {GPE - country}. Using fine-grained classes, the model is able to probabilistically narrow-down the set of possible candidates for "England" leading to correct disambiguation of the entity.

### Usage
* First we need to download the requirements
```
pip install -r requirments.txt
```