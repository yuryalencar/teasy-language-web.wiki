### Protocol
***

#### Objectives
This Systematic Mapping is intended to map the DSLs to functional tests and their features, drawbacks, beneficits and trends. In order to verify the largest deficits and beneficits within the current scenario, and propose a new domain specific language for functional tests for mitigate the drawbacks found and unite most of the benefits and trends.

#### PICOC
* **Population:** All published articles that propose or use a DSL for functional testing.
* **Intervention:** All DSLs for functional tests and their features, drawbacks and beneficits.
* **Comparison:** Not included because the objective is detect drawbacks for mitigate and unite the most beneficits found. 
* **Outcome:** Set of DSLs for functional testing along with most drawbacks, benefits and trends.
* **Context:** State of art, analyzing academic studies 

#### Research Questions
| ID | Research Question |
| ------------- | ------------- |
| RQ01 | The reported DSL products (e.g., generated scripts and models) are applied to which domains? |
| RQ02 | What are the DSL features (structural and behavioural)? |
| RQ03 | What technologies and notation were used for the development of DSL functional testing? |
| RQ04 | What technique / approach / method does DSL use to ensure coverage of the generated tests? |
| RQ05 | How System Under Testing (SUT) input data are represented into the models? |
| RQ06 | What are the benefits, drawbacks and trends related to the use of DSL for functional testing? |

#### Search Strategy
* For the inclusion or exclusion of articles, the titles, abstracts and conclusion are read in order to verify and perform a pre-selection of studies that present a DSL for functional tests.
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

|Source Name | URL | Search String | Number of Studies Returned
| ------------- | ------------- | ------------- | ------------- |
| ACM Digital Library | http://portal.acm.org | ((dsl OR dsml OR "domain specific language" OR "domain-specific language"  OR "domain-specific-language" OR "domain specific model* language" OR "domain-specific model* language" OR "domain specific model*-language" OR "domain-specific-model*-language") AND ("black box test*" OR "black-box test*" OR "functional test*" OR "regression test*" OR "acceptance test*")) | 16 |
| IEEE Digital Library | http://ieeexplore.ieee.org | ((dsl OR dsml OR "domain specific language" OR "domain specific model* language") AND ("functional test*" OR "black box test*" OR "regression test*" OR "acceptance test*")) | 442 |
| Science Direct | http://www.sciencedirect.com | (("domain specific language" OR "domain specific model language" OR "DSL " OR "DSML") AND ("black box test" OR "functional test" OR "regression test" OR "acceptance test")) | 225 |
| Scopus | http://www.scopus.com | TITLE-ABS-KEY((dsl OR dsml OR "domain specific language" OR "domain-specific language" OR "domain-specific-language" OR "domain specific model* language" OR "domain-specific model* language" OR "domain specific model*-language" OR "domain-specific-model*-language") AND ("black box test*" OR "black-box test*" OR "functional test*" OR "regression test*" OR "acceptance test*")) AND (LIMIT-TO (SUBJAREA, "COMP")) AND (LIMIT-TO(LANGUAGE, "English")) | 33 |
| Springer Link | http://link.springer.com | ((dsl OR dsml OR "domain specific language" OR "domain-specific language" OR "domain-specific-language" OR "domain specific model* language" OR "domain-specific model* language" OR "domain specific model*-language" OR "domain-specific-model*-language") AND ("black box test*" OR "black-box test*" OR "functional test*" OR "regression test*" OR "acceptance test*")) | 335 |
| EI Compendex | http://www.engineeringvillage.com | ("domain-specific language" OR "domain specific language" OR "domain-specific-language" OR "domain specific modeling language" OR "domain-specific modeling language" OR "domain-specific-modeling language" OR "domain-specific-modeling-language" OR "DSL " OR "DSML") AND ("functional testing" OR "black box test" OR "black-box test" OR "black box testing" OR "black-box testing" OR "functional test" OR "regression test" OR "regression testing" OR "acceptance test" OR "acceptance testing") | 26 |

#### Selection Criteria
| ID | Inclusion Criteria |
| ------------- | ------------- |
| IC01 | The primary study must explicitly propose or present a DSL for functional testing. |

| ID | Exclusion Criteria |
| ------------- | ------------- |
| EC01 | Articles written in languages ​​other than English. |
| EC02 | The study does not present a DSL for functional tests or the use of one. |

### Quality Assessment Checklist
***

#### Questions
| ID | Quality Assessment |
| ------------- | ------------- |
| QA01 | The study present the DSL main features ? |
| QA02 | The study present in which domains the DSL generated scripts can be applied? |
| QA03 | The study present how the System Under Testing (SUT) data are represented into the models? |
| QA04 | The study present a DSL in a metamodel or conceptual model format? |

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
| Study objective clearly stated? | Boolean Field |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | String Field |

| Question | DSLs for Functional Tests | Notes to reviewer |
| -------- | ------------- | ------------- |
| RQ01 | Domain for which DSL generates test scripts | String Field |
| RQ02 | DSL Features | String Field |
| RQ03 | Technologies and Notations used in DSL development | String Field |
| RQ03 | Is a textual or graphical DSL | String Field |
| RQ04 | Technique / approach / method to ensure coverage of system with test cases | String Field |
| RQ05 | System Under Testing (SUT) data are represented in the models and how they are represented | String Field |
| RQ06 | Benefits in using DSL	 | String Field |
| RQ06 | Drawbacks in using DSL	 | String Field |