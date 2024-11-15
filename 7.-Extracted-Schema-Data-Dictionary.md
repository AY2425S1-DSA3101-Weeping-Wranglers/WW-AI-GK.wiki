# nodes
## COMPANY 
_Example: {"name": "Prisma", "ticker_code": "PRISMA.ST, "founded_year": 2016}_

Variables of COMPANY:
* **name**: String. The official name of the company. _(Prisma)_
* **ticker_code**: String. The stock ticker symbol associated with the company. _(PRISMA.ST)_
* **founded_year**: Int. The year the company was founded. _(2016)_

## COUNTRY
_Example: {"source_city": "Santa Clara", "name": "Cuba", "iso2": "CU", "iso3": "CUB", "population": 1270, "gdp": 17601, "corporate_tax_rate": 33}_

Variables of COUNTRY:
* **source_city**: String. The source city of the country. _(Santa Clara)_
* **name**: String. Name of the country. _(Cuba)_
* **iso2**: String. The two-letter country code. _(CU)_
* **iso3**: String. The three-letter country code. _(CUB)_
* **population**: Int. Population of the country. _(1270)_
* **gdp**: Int. GDP of the country. _(17601)_
* **corporate_tax_rate**: Corporate tax rate of the country. _(33)_

## INDUSTRY
_Example: {'name': 'artificial intelligence', 'SIC_code': None, 'industry_group': None, 'subindustry_desc': None, 'primary_activity': None}_

Variables of INDUSTRY:
* **name**: String. Name of the industry. _(artificial intelligence)_
* **SIC_code**: Int. Standard Industrial Classification code of the industry.
* **industry_group**: String. Group that the industry belongs to.
* **subindustry_desc**: String. A more specific segment of the industry.
* **primary_activity**: String. Primary activity of the industry.

## Region
_Example: {"name": "EU", "m49": 150}_

Variables of Region:
* **name**: String. Name of the region. _(EU)_
* **m49**: Int. A code defined by the United Nations Statistics Division as part of the Standard Country or Area Codes for Statistical Use. _(150)_

## Product
_Example: {'name': 'Adobe Creative Cloud'}_

Variables of Product:
* **name**: String. Name of the product. _(Adobe Creative Cloud)_

# relationships
## PARTNERS_WITH
Relationship indicating partnerships with other companies.
_Example: {'company_name_1': 'Chubb Limited', 'company_name_2': 'ADP Indemnity', 'type': 'suppliers'}_

Variables of PARTNERS_WITH:
* **company_name_1**: String. Name of company 1 in the partnership. _(Chubb Limited)_
* **company_name_2**: String. Name of company 2 in the partnership. _(ADP Indemnity)_
* **type**: String. Type of the partnership. _(suppliers)_

## COMPETES_WITH
Relationship indicating competitors of the companies.
_Example: {'company_name_1': 'Adobe Illustrator', 'company_name_2': 'Adobe', 'type': None}_

Variables of COMPETES_WITH:
* **company_name_1**: String. Name of company 1 in the competetorship. _(Adobe Illustrator)_
* **company_name_2**: String. Name of company 2 in the competetorship. _(Adobe)_
* **type**: String. Type of the competitorship.

## SUBSIDIARY_OF
Relationship indicating the parent companies of subsidiaries
_Example: {'company_name_1': 'Arm', 'company_name_2': 'Arm Holdings', 'type': 'subsidiary'}_

Variables of SUBSIDIARY_OF:
* **company_name_1**: String. Name of the company which provides a subsidiary. _(Arm)_
* **company_name_2**: String. Name of the company which receives a subsidiary. _(Arm Holdings)_
* **type**: String. Type of subsidiary. _(subsidiary)_

## HEADQUARTERS_IN 
Relationship indicating the headquarters location of the companies.
_Example: {'company_name': 'Adobe', 'country_name': 'United States'}_

Variables of HEADQUARTERS_IN:
* **company_name**: String. Name of the company. _(Adobe)_
* **country_name**: String. Country name in which the headquarter company operates. _(United States)_

## OPERATES_IN_COUNTRY
Relationship indicating countries in which the companies operate.
_Example: {'company_name': 'Adobe', 'country_name': 'United States', 'net sales': -2628841, 'headcount': 7353}_

Variables of OPERATES_IN_COUNTRY:
* **company_name**: String. Name of the company. _(Adobe)_
* **country_name**: String. Country name in which the company operates. _(United States)_
* **net sales**: Int. Net sales value of the company. _(-2628841)_
* **headcount**: Int. Number of employees of the company. _(7353)_

## IS_INVOLVED_IN
Relationship indicating the industry involvement of companies.
_Example: {'company_name': 'Adobe', 'industry_name': 'software'}_

Variables of IS_INVOLVED_IN:
* **company_name**: String. Name of the company. _(Adobe)_
* **industry_name**: String. Industry in which the company involves. _(software)_

## IS_IN
Relationship indicating regions in which the countries belong.
_Example: {"country_name": "Belarus", "region_name": "EU"}_

Variables of IS_IN:
* **country_name**: String. Name of the country. _(Belarus)_
* **region_name**: String. Region in which the country belongs. _(EU)_

## PRODUCES 
Relationship indicating products in which the companies produce.
_Example: {"company_name": "NVIDIA Corporation", "product_name": "integrated graphics processors"}_

Variables of PRODUCES:
* **company_name**: String. Name of the company. _(NVIDIA Corporation)_
* **product_name**: String. Name of the product that the company produces. _(integrated graphics processors)_






