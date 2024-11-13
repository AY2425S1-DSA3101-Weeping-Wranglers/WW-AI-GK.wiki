# Entity Resolution
Entity Resolution (ER) is the process of identifying, matching, and linking records that refer to the same real-world entity across or within datasets. For example, if I have "NUS" in my dataset, and I also have "National University of Singapore" in my dataset, entity resolution aims to recognize both as the same organization.

# ReFinED transformer
Our approach is to use the ReFinED transformer from [this repo](https://github.com/ardentaegis17/ReFinED). ReFinED is an entity linking system which links entity mentions in documents to their corresponding entities in Wikipedia or Wikidata (over 30M entities). The combination of accuracy, speed, and scalability of ReFinED means the system is capable of being deployed to extract entities from web-scale datasets with higher accuracy and an order of magnitude lower cost than existing approaches. This means that compared to other libraries like spacy, we can classify entities to a higher precision. However, the reason why we do not use this transformer for entity extraction despite all the advantages is because ReFinED can only extract entities but not relations.

## Key Features
### Fine-Grained Entity Disambiguation:
* ReFinED is built to disambiguate entities in complex contexts, which is challenging due to the ambiguity and overlap between names or terms. For instance, if a sentence contains “Apple” and “Washington,” ReFinED can distinguish whether “Apple” refers to the company or fruit and whether “Washington” refers to a person or a location.

### Transformer-Based Architecture:
* ReFinED leverages the transformer architecture, commonly seen in models like BERT and GPT, for contextual understanding. This architecture allows it to capture dependencies and relationships between words in sentences, making it especially effective for understanding ambiguous entities.

### Large Knowledge Base:
* It uses a rich knowledge base, which could include encyclopedic sources like Wikipedia or custom databases, to map resolved entities to unique identifiers. This knowledge base provides context for entities that are rare or ambiguous in nature.

### Entity Linking and Resolution:
* Entity Linking: Given a text, the model can link mentions of entities to entries in the knowledge base.
* Entity Resolution: It consolidates multiple mentions of the same entity (even with different names or formats) across various documents or within a single document, ensuring consistency.

## Advantages
* High Accuracy: By using deep contextual analysis and attention mechanisms, ReFinED achieves high accuracy in disambiguating entities.
* Scalability: The transformer architecture is highly parallelizable, making it suitable for large-scale applications.
* Customization: It can be tailored to specific industries or tasks by integrating custom knowledge bases or fine-tuning on domain-specific data.

## Example
The sentence "England qualified for the 1970 FIFA World Cup in Mexico as reigning champions.", ReFinED predicts "England" → {national football team} and "Mexico" → {country}; while spaCy maps both "England" and "Mexico" → {GPE - country}. Using fine-grained classes, the model is able to probabilistically narrow-down the set of possible candidates for "England" leading to correct disambiguation of the entity.

## Usage
* First we need to download the requirements
```
pip install -r requirments.txt
```

* Then we can use the model, where text = data is the full text for the document.
```
from refined.inference.processor import Refined

text = data
refined = Refined.from_pretrained(model_name='wikipedia_model_with_numbers',
                                  entity_set="wikipedia")
spans = refined.process_text(text)

print(spans)
```

## Evaluation
* There are multiple ways to evaluate the output, but we chose the most straightforward way - by checking the no. of successful links of a specific entity to Wikipedia articles
```
print(len(spans))
for span in spans:
    if isinstance(span.predicted_entity,type(spans[3].predicted_entity)): 
        i += 1
print(i)
```

* To provide a more concrete example, we try to test the ambiguous word "Apple" and see if it correctly maps to the organization instead of the fruit.
```
def find_apple_entities(spans):
    apple_related = []
    for span in spans:
        entity_name = span.text  
        entity_info = span.predicted_entity 
        if "Apple" in entity_name:
            apple_related.append(span)
        elif entity_info is not None and hasattr(entity_info, 'wikipedia_entity_title'):
            if entity_info.wikipedia_entity_title and "Apple" in entity_info.wikipedia_entity_title:
                apple_related.append(span)
    
    return apple_related

apple_entities = find_apple_entities(spans)
for entity in apple_entities:
    print(entity.text, entity.predicted_entity)
```
The output is something like this
```markdown
Apple Watch Ultra Entity not linked to a knowledge base
Apple Watch Entity(wikidata_entity_id=Q18010946, wikipedia_entity_title=Apple Watch)
Apple Watch SE Entity(wikidata_entity_id=Q99355766, wikipedia_entity_title=Apple Watch SE)
Apple TV Entity(wikidata_entity_id=Q270285, wikipedia_entity_title=Apple TV)
...