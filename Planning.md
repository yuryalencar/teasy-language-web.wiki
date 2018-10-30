### Protocol
***

#### Objectives
This Systematic Mapping is intended to map the DSLs to functional tests and their features.

#### PICOC
* **Population:** All published articles related to DSL for functional tests
* **Intervention:** All DSLs for functional tests and their features
* **Comparison:** Not included
* **Outcome:** Set of DSLs for functional tests
* **Context:** State of art, analyzing academic studies 

#### Research Questions
1. What are the main features of DSL for functional testing presented?
2. What technologies were used for the development of DSL functional testing?
3. What is the percentage coverage of the generated test cases?*
4. Which method for sequence generation is used?
5. How are System Under Testing (SUT) related test data being entered into the models?
6. What is the storage format and model import used by DSL for functional testing?
7. What are the benefits and problems reported in the DSL for functional testing studies investigated in the functional testing process?

#### Search Strategy
* For the inclusion or exclusion of articles, the titles and abstracts are read in order to verify and perform a pre-selection of studies that present a DSL for functional tests.
* For an article to be accepted, it must have at least one of the inclusion criteria. However, if the study has an exclusion criterion, it will be removed from the selection.
* Thereafter, a full reading of the selected studies will be conducted in order to respond to the specified research questions. For this purpose, the data extraction form described in this plan will be used. Quality questions will also be used to evaluate articles according to their contribution to the study.
* Studies can also be excluded during full reading if they exhibit any of the exclusion criteria.

#### Keywords and Synonyms
| Keyword | Synonyms | Related to |
| ------------- | ------------- | ------------- |
| Domain-Specific Language | domain specific language, domain-specific-language, domain specific modeling language, domain-specific modeling language, domain-specific-modeling language, domain-specific-modeling-language, DSL, DSML | Outcome|
| Functional testing | black box test, black-box test, black box testing, black-box testing, functional test, regression test, regression testing | Intervention |

#### Search String and Sources

| Base Search String |
| ------------- |
| ("domain-specific language" OR "domain specific language" OR "domain-specific-language" OR "domain specific modeling language" OR "domain-specific modeling language" OR "domain-specific-modeling language" OR "domain-specific-modeling-language" OR "DSL " OR "DSML") AND ("functional testing" OR "black box test" OR "black-box test" OR "black box testing" OR "black-box testing" OR "functional test" OR "regression test" OR "regression testing") |

| Name Source | URL | Search String | Quantidade de Artigos Retornados
| ------------- | ------------- | ------------- | ------------- |
| ACM Digital Library | http://portal.acm.org | ((dsl OR dsml OR "domain specific language" OR "domain-specific language"  OR "domain-specific-language" OR "domain specific model* language" OR "domain-specific model* language" OR "domain specific model*-language" OR "domain-specific-model*-language") AND ("black box test*" OR "black-box test*" OR "functional test*" OR "regression test*")) | 12 |
| IEEE Digital Library | http://ieeexplore.ieee.org | ((dsl OR dsml OR "domain specific language" OR "domain specific model* language") AND ("functional test*" OR "black box test*" OR "regression test*")) | 339 |
| Science Direct | http://www.sciencedirect.com | (("domain specific language" OR "domain specific model language" OR "DSL " OR "DSML") AND ("black box test" OR "functional test" OR "regression test")) | 192 |
| Scopus | http://www.scopus.com | TITLE-ABS-KEY((dsl OR dsml OR "domain specific language" OR "domain-specific language" OR "domain-specific-language" OR "domain specific model* language" OR "domain-specific model* language" OR "domain specific model*-language" OR "domain-specific-model*-language") AND ("black box test*" OR "black-box test*" OR "functional test*" OR "regression test*")) AND (LIMIT-TO (SUBJAREA, "COMP")) AND (LIMIT-TO(LANGUAGE, "English")) | 28 |
| Springer Link | http://link.springer.com | ((dsl OR dsml OR "domain specific language" OR "domain-specific language" OR "domain-specific-language" OR "domain specific model* language" OR "domain-specific model* language" OR "domain specific model*-language" OR "domain-specific-model*-language") AND ("black box test*" OR "black-box test*" OR "functional test*" OR "regression test*")) | 268 |

#### Selection Criteria
| ID | Inclusion Criteria |
| ------------- | ------------- |
| IC01 | The primary study must explicitly propose a DSL for functional testing. |
| IC02 | The primary study must explicitly present the use of a DSL for functional tests. |

| ID | Exclusion Criteria |
| ------------- | ------------- |
| EC01 | Articles written in languages ​​other than English. |
| EC02 | Studies that present a portion of the DSL for functional testing only for some study in which the main objective is not the use of DSL. |
| EC03 | The study does not present a DSL for functional tests or the use of one. |
| EC04 | Studies that have less than 4 pages. |

### Quality Assessment Checklist
***
| ID | Quality Assessment |
| ------------- | ------------- |
| QA01 | Primary studies that contain some type of evaluation and contain some type of analysis, showing the results achieved. |
| QA02 | Works whose content presents a DSL for functional tests in the form of a metamodel or conceptual demonstration. |


### Data Extraction Form
***

| Data to be extracted | Notes to reviewer |
| ------------- | ------------- |
| Title of study |  |
| Author | |
| Year of publication | |
| Time | Time when study took place (rather than date of publication) |
| Study objective clearly stated? | |
| Study objective as stated by authors | |
| Inclusion of sufficient data to assess validity of conclusions? | |

| DSLs for Functional Tests | Notes to reviewer |
| ------------- | ------------- |
| DSL Domain |  |
| Technologies used |  |
| Coverage of test cases | What is the coverage rate of DSL testing. |
| Benefits in use |  |
| Problems in use |  |
| Storage format |  |
| Export format |  |
| Features |  |
| Supports drag in drop tests? |  |
| How to Create Test Cases |  |
| Is a textual or graphical DSL |  |
| Number of errors found |  |
| Used in large projects |  |

