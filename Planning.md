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
3. What technique / approach / method does DSL use to ensure coverage of the generated tests?
4. How are System Under Testing (SUT) related test data being entered into the models?
5. What is the import format and model import used by DSL for functional testing?
6. What are the benefits and problems reported in the DSL for functional testing studies investigated in the functional testing process?

#### Search Strategy
* For the inclusion or exclusion of articles, the titles and abstracts are read in order to verify and perform a pre-selection of studies that present a DSL for functional tests.
* For an article to be accepted, it must have at least one of the inclusion criteria. However, if the study meet an exclusion criterion, it will be removed from the selection.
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
| ("domain-specific language" OR "domain specific language" OR "domain-specific-language" OR "domain specific modeling language" OR "domain-specific modeling language" OR "domain-specific-modeling language" OR "domain-specific-modeling-language" OR "DSL " OR "DSML") AND ("functional testing" OR "black box test" OR "black-box test" OR "black box testing" OR "black-box testing" OR "functional test" OR "regression test" OR "regression testing" OR "acceptance test" OR "acceptance testing") |

| Name Source | URL | Search String | Quantidade de Artigos Retornados
| ------------- | ------------- | ------------- | ------------- |
| ACM Digital Library | http://portal.acm.org | ((dsl OR dsml OR "domain specific language" OR "domain-specific language"  OR "domain-specific-language" OR "domain specific model* language" OR "domain-specific model* language" OR "domain specific model*-language" OR "domain-specific-model*-language") AND ("black box test*" OR "black-box test*" OR "functional test*" OR "regression test*" OR "acceptance test*")) | 16 |
| IEEE Digital Library | http://ieeexplore.ieee.org | ((dsl OR dsml OR "domain specific language" OR "domain specific model* language") AND ("functional test*" OR "black box test*" OR "regression test*" OR "acceptance test*")) | 440 |
| Science Direct | http://www.sciencedirect.com | (("domain specific language" OR "domain specific model language" OR "DSL " OR "DSML") AND ("black box test" OR "functional test" OR "regression test" OR "acceptance test")) | 225 |
| Scopus | http://www.scopus.com | TITLE-ABS-KEY((dsl OR dsml OR "domain specific language" OR "domain-specific language" OR "domain-specific-language" OR "domain specific model* language" OR "domain-specific model* language" OR "domain specific model*-language" OR "domain-specific-model*-language") AND ("black box test*" OR "black-box test*" OR "functional test*" OR "regression test*" OR "acceptance test*")) AND (LIMIT-TO (SUBJAREA, "COMP")) AND (LIMIT-TO(LANGUAGE, "English")) | 33 |
| Springer Link | http://link.springer.com | ((dsl OR dsml OR "domain specific language" OR "domain-specific language" OR "domain-specific-language" OR "domain specific model* language" OR "domain-specific model* language" OR "domain specific model*-language" OR "domain-specific-model*-language") AND ("black box test*" OR "black-box test*" OR "functional test*" OR "regression test*" OR "acceptance test*")) | 335 |
| EI Compendex | http://www.engineeringvillage.com | ("domain-specific language" OR "domain specific language" OR "domain-specific-language" OR "domain specific modeling language" OR "domain-specific modeling language" OR "domain-specific-modeling language" OR "domain-specific-modeling-language" OR "DSL " OR "DSML") AND ("functional testing" OR "black box test" OR "black-box test" OR "black box testing" OR "black-box testing" OR "functional test" OR "regression test" OR "regression testing" OR "acceptance test" OR "acceptance testing") | 26 |

#### Selection Criteria
| ID | Inclusion Criteria |
| ------------- | ------------- |
| IC01 | The primary study must explicitly propose a DSL for functional testing. |
| IC02 | The primary study must explicitly present the use of a DSL for functional tests. |

| ID | Exclusion Criteria |
| ------------- | ------------- |
| EC01 | Articles written in languages ​​other than English. |
| EC02 | The study does not present a DSL for functional tests or the use of one. |

### Quality Assessment Checklist
***

#### Questions
| ID | Quality Assessment |
| ------------- | ------------- |
| QA01 | Does the study present the main functionalities of DSL functional testing? |
| QA02 | Does the study outline which technologies were used to create DSLs for functional tests? |
| QA03 | Does the study present any metrics or data related to the coverage of the DSL-generated test cases of functional tests? |
| QA04 | The study shows which method used to generate the sequence of test cases used? |
| QA05 | Does the study show how to enter SUT data into DSL for functional testing? |
| QA06 | Does the study present the importformat of the models created for the creation of the tests? |
| QA07 | Does the study present the export format of the models created for the creation of the tests? |
| QA08 | Does the study present problems encountered in using DSL for functional testing purposes? |
| QA09 | Does the study present benefits encountered in using DSL for functional testing purposes? |
| QA10 | Does the study present DSL for functional tests in the form of a metamodel or conceptual demonstration? |
| QA11 | Does the study contain any type of assessment and contain some sort of analysis, showing the results achieved? |
| QA12 | The studies only present a portion of the DSL for functional testing, however the main objective is not to use DSL? |

#### Answers
| Description | Weight |
| ------------- | ------------- |
| Yes | 1.0 |
| Partially | 0.5 |
| No | 0.0 |

### Data Extraction Form
***

| Data to be extracted | Notes to reviewer |
| ------------- | ------------- |
| Title of study | String Field |
| Authors | String Field |
| Year of publication | Date Field |
| Time | String Field - Time when study took place (rather than date of publication) |
| Study objective clearly stated? | Boolean Field |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | String Field |

| Question | DSLs for Functional Tests | Notes to reviewer |
|  | ------------- | ------------- |
|  | DSL Domain | String Field |
|  | Technologies used in development | String Field |
|  | Technique / approach / method to ensure coverage of test cases | String Field |
|  | Benefits in using DSL	 | String Field |
|  | Problems in using DSL	 | String Field |
|  | Models format to import | String Field |
|  | Models format to export | String Field |
|  | DSL Features | String Field |
|  | How to enter SUT data in models ? | String Field |
|  | Is a textual or graphical DSL | String Field |
|  | Number of errors found related to an example system | Integer Field |
|  | Used in large projects | Boolean Field |

