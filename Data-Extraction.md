#### A01 - A process for evidence-based engineering of domain-specific languages (2018)
| Data | Response |
| ---- | -------- |
| Title of Study | A process for evidence-based engineering of domain-specific languages. |
| Authors | Michael Felderer and Fabian Jeschko. |
| Year of publication | 2018. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | All data are presented in this study. |
| DSL Name | Gherkin. |
| Use or propose a DSL? | Use. |
| DSL Features |In this study, they use Gherkin which is a DSL for BDD. The Gherkin helps to convert structured natural language statements into executable tests. Gherkin is a DSL based on the Given-When-Then canvas to describe preconditions, events as well as outcomes in the form of behavior centered tests that support the communication between business and technical stakeholders. Tests in Gherkin are interpreted by the framework Cucumber. Define Variables using tables for parametrization directly in Gherkin. |
| Which DSL focus domain? | All applications using test-driven specification approach for acceptance tests. All applications because the DSL does not generate a Test Script, for this require a Framework called Cucumber. |
| Technologies and Notations used in DSL development | Xtext. |
| DSL type | Gherkin is a textual DSL. |
| Technique/approach/method to ensure coverage of the system with test cases | If it exists it is not presented in this study. Probably does not exist because it depends on the scenarios described to create the tests. |
| System Under Testing (SUT) data are represented in the models and how they are represented | The Given-When-Then pattern describing the initial state of the system, the event or action is taken, and the expected outcome, respectively. There are two more types of steps called And and But, used after Given and When-steps, respectively, to add additional pre or post-conditions. Scenario outlines may have one or more examples defined in additional data tables that contain concrete test values for several test runs. The table headers define variable names that can be used in the scenario text via between the brackets <> to refer to specific values. Finally, tags, that start with @, allow to organize features and scenarios. |
| Benefits in using DSL | A DSL is optimized for a given class of domain specific. In the Gherkin, case helps a apply BDD techniques and helps to convert structured natural language statements into executable tests (Authors not present all benefits because the objective this paper proposes a new Process for creating a DSL, not a new DSL). |
| Drawbacks in using DSL | A DSL can be too hard to adapt by its domain users (Authors Generalizing the DSLs because the objective this paper proposes a new Process to create a DSL, not a new DSL). The accord with authors a drawback is the basic Gherkin DSL does not contain suitable validation rules showing warnings if the number of specific elements is extraordinarily high (Refinement implemented in this study). |
| Trends in using DSL | Because within the DSL community, researchers are much more interested in creating new techniques and languages, than performing empirical evaluations, e.g. on the comprehension of DSLs compared to general-purpose languages. A possible trend is empirical evaluations into new DSLs created. |
| Others comments about study | In this paper, the DSL Gherkin is implemented and refinement using Xtext and a proposed process. The study focus is a new process to create a DSL using evidence-based engineering, unlike most of the cases where develop in ad hoc mode. |
---------------------------------------------

#### A02 - A Script-Based Testbed for Mobile Software Frameworks (2008)
| Data | Response |
| ---- | -------- |
| Title of Study | A Script-Based Testbed for Mobile Software Frameworks. |
| Authors | Walter Hargassner, Thomas Hofer, Claus Klammer, Josef Pichler and Gernot Reisinger. |
| Year of publication | 2008. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? |If DSL presented is not upgraded it will not be useful for most current mobile applications. Not exists a evaluation the Tbl in real scenario. |
| DSL Name | Tbl (Testbed Language). |
| Use or propose a DSL? | This study proposes to Tbl along with Testbed in the APOXI Framework. |
| DSL Features | The Tbl script code provides about 50 instructions that are executed by an interpreter. Instructions fall into two categories: general instructions and test instructions. The first category includes instructions for control flow, arithmetic and relational operations, assignments, and field access. The second category includes instructions for testing purpose like invocation of test drivers, sending and receiving events and so on. |
| Which DSL focus domain ? | The Tbl intended for implementing test cases for mobile systems, but in 2008 mobille systems is not has Android, iOS or Windows Phone as OS. |
| Technologies and Notations used in DSL development | The Tbl is developed a fullfeatured development environment based on the Eclipse platform with editor, problem view, console view, launch configuration dialogs and more as expected from a development environment. |
| DSL type | The Tbl is a Textual DSL |
| Technique/approach/method to ensure coverage of system with test cases | Does not presented this data. |
| System Under Testing (SUT) data are represented in the models and how they are represented | All data are presented directly in Tbl Script you can simulate the protocol stack for both sending and receiving events from a test script, the language provides functions to create, send, and receive such events. Events like SDL signals optionally have a payload containing data sent between processes. Tbl provides functions for every event mechanism to create the payload of an event. In case of SDL, the function takes the signal name to create the corresponding signal payload on C++ side. |
| Benefits in using DSL | About Tbl the authors state that this is a minimalist language, including concepts used for testing and are high level, facilitating the implementation of test cases. |
| Drawbacks in using DSL | Does not presented this data. |
| Trends in using DSL | The usage of a scripting language together with full-fledged tool support to create, maintain, and execute test scripts. |
| Others comments about study | This study present a new testbed into APOXI Framework. APOXI is an object-oriented application framework for rapid development of man machine interfaces (MMIs) and integration of various applications for mobile communication products, i.e. mobile handsets. The Tbl is a Script language that simulates function calls from MMI to SUT. Sends the SDL signal to the protocol stack. Declaration events can be consumed and verified. Simulates the response back from the protocol stack to the SUT. You can create an SDL signal and initialize and send it to the SUT. For reasons of simplicity, Tbl knows only two kinds of literals: numbers and strings, whereas logical values are number values 0 and 1 Literal values may be assigned to variables. Tbl is dynamically typed so the variable type is inferred from the right side expression of an assignment. After the assignment, variables have a type that can be checked for other operations. Tbl knows arrays of a single element type or of variant element types. Tbl knows structure types commonly used to define the payload of signals. |
---------------------------------------------
#### A03 - A Testing Tool for Web Applications Using a Domain-Specific Modelling Language and the NuSMV Model Checker (2013)
| Data | Response |
| ---- | -------- |
| Title of Study | A Testing Tool for Web Applications Using a Domain-Specific Modelling Language and the NuSMV Model Checker. |
| Author | Arne-Michael Torsel. |
| Year of publication | 2013. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | Lack a DSL evaluation into large projects. |
| DSL Name | This data is not presented. |
| Use or propose a DSL? | Propose. |
| DSL Features | This DSL models the structure of a web application, express dependencies between workflows in the model, can include reference external test data (using XML) and abstracts from implementation specification data as for example HTML Ids. |
| Which DSL focus domain ? | The focus of this dsl is in web applications. |
| Technologies and Notations used in DSL development | For the development of this DSL Xtext and Xtend was used. |
| DSL type | This is a Textual DSL. |
| Technique/approach/method to ensure coverage of system with test cases | User chooses a coverage goal. Example: Covering all transitions or trying to build a tour over all states. For that, DSL and coverage criterion are translated into a NuSMV model. |
| System Under Testing (SUT) data are represented in the models and how they are represented | Using a UI Mapping. Introducing the views and transitions between them. |
| Benefits in using DSL | Support to build the model at the same time as the application for this way crosschecks can be performed to ensure both the validity of the application and the model. Support the test-driven development approach because the model can be created prior to the software since the implementation details are isolated in the UI mapping file. Supports the two popular tools: Selenium 2 and Canoo WebTest. Used for create tests scripts and regression tests. |
| Drawbacks in using DSL | Ability for hierarchical model composition, because a simple flattening of the models could lead to very large models that may not be processible by NuSMV within reasonable amounts of time and memory. |
| Trends in using DSL | Inclusion of user specified sub-paths in generated test sequences. |
| Others comments about study | This study present a model-based testing approach for web applications based on a domain-specific language model. NusMV is executed and the generated specifications are checked. The resulting counterexample traces are converted into test tool independent test cases. At this point application implementation specific information that were missing from the DSL for abstraction reasons are integrated into the test cases. This is done using an UI mapping file that serves to map abstract identifiers from the model to concrete information needed for test execution as for example HTML Id‘s or XPath expressions to locate web page elements or URLs of web pages that need to be accessed directly. New test tools can be supported simply by adding templates. At the moment, the research tool supports the two popular tools Selenium 2 and Canoo WebTest. |
---------------------------------------------

#### A04 - A Textual Domain-Specific Language Based on the UML Testing Profile (2015)
| Data | Response |
| ---- | -------- |
| Title of Study | A Textual Domain-Specific Language Based on the UML Testing Profile. |
| Author | Johannes Iber, Nermin Kajtazovic, Georg Macher, Andrea Holler, Tobias Rauter, and Christian Kreiner. |
| Year of publication | 2015. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they All data are presented in this study? | All data are presented in this study. |
| DSL Name | Ubtl (UTP-based Test Language). |
| Use or propose a DSL? | Propose |
| DSL Features | Use only particular aspects of UTP (Declarations and Definitions) and has integration with Simulink and Matlab. (The author says that Utbl is not limited to these integrations). |
| Which DSL focus domain? | Does not belong to a specific domain, all kinds of software can use, depends on the test generator. |
| Technologies and Notations used in DSL development | Ubtl is java based and implemented using Xtext and Xtend. |
| DSL type | Ubtl is a Textual DSL. |
| Technique/approach/method to ensure coverage of system with test cases | Using DSL depends on the Test Engineer because it defines test cases, but DSL generates a UML / UTP model (just like another verification mode can be used). |
| System Under Testing (SUT) data are represented in the models and how they are represented | This language is composed of declarations and definitions. In declarations has a SUT element, where the SUT data are inserts. |
| Benefits in using DSL | This main benefits of this DSL is use only particular aspects of UTP,  thereby allowing the MDD process to be narrowed to a specific need,  such as supporting code generation facilities for certain types of tests or even specific statements within tests. This textual language is automatically compiled to UML in conjunction with UTP. The benefit of using Ubtl for a code generator is that related UML and UTP models are always generated in the same way. Another advantage is that a test engineer engaged in developing tests is prevented from providing specifications that contain UML or UTP elements and features not supported by the underlying code generators. For creating tests using this DSL can use Eclipse IDE for Ubtl, which automatically validates whether the code contains errors or missing properties and provides content assistance. |
| Drawbacks in using DSL | This data is not presented in this study. |
| Trends in using DSL | This study present a Model-driven Development (MDD) as a promising engineering discipline for development challenges. |
| Others comments about study | Ubtl is a powerful DSL and has several integrations. In this study also contain a study of case applied to automotive systems domain. |
---------------------------------------------

#### A05 - Accelerating Test Automation through a Domain Specific Language (2017)
| Data | Response |
| ---- | -------- |
| Title of Study | Accelerating Test Automation through a Domain Specific Language. |
| Authors | Anurag Dwarakanath, Dipin Era, Aditya Priyadarshi, Neville Dubash, and Sanjay Podder. |
| Year of publication | 2017. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | This study case does not create a block in users with experience in Gherkin, in this case, influence an ATAP use and manual test engineers gain helps in using certain features of the tool, impacting in the final result. Another problem is the first scenario not included to calculate a median the manual test engineers, claiming of this not attempted. Including the first scenarios, a true result is 62,5. The manual testers also requested for help on numerous occasions including ways to create a project (ATAP uses Maven to create projects), ways to rename a file, how to navigate between views and where the reports are generated and are has an impact in the study of the case. |
| DSL Name | ATAP DSL (DSL is included in ATAP - Accelerating Test Automation Platform). |
| Use or propose a DSL? | Propose |
| DSL Features | This DSL allows a tester to author automation test scripts in an English-like language.  This DSL is Gherkin-like and allows generate a Java code using Selenium WebDriver. Edit code in running, through script pause. |
| Which DSL focus domain? | This DSL has a focus in Web Applications. |
| Technologies and Notations used in DSL development | The ATAP DSL has been implemented using the Xtext and Xbase frameworks and follows the Gherkin syntax and the code generation is written using the Xtend programming language. |
| DSL type | This study presents a Textual DSL. |
| Technique/approach/method to ensure coverage of the system with test cases | These data are not presented in this study. It only states the coverage of the tests, based on the scenarios described. |
| System Under Testing (SUT) data are represented in the models and how they are represented | A test automation script in ATAP consists of two files – one file where the objects are declared and the other where the test steps are declared.  |
| Benefits in using DSL | This DSL allows making it easy to author and maintain the automation scripts. Converts the statements written in the DSL into Java code using Selenium WebDriver and has a Gherkin syntax. |
| Drawbacks in using DSL | An ATAP DSL problem is the time to verify that the test script is functional, through the test and debug a test script. |
| Trends in using DSL | Reduce test and debug time for a test script to ensure a functional script. |
| Others comments about study | This ATAP DSL is functional and easy to learn, but of the DSL evaluation used contains problems and not contains a method for coverage using the only DSL for this required a test engineer experience. |
---------------------------------------------

#### A06 - Achieving Test Automation with Testers Without Coding Skills: An Industrial Report (2018)
| Data | Response |
| ---- | -------- |
| Title of Study | Achieving Test Automation with Testers Without Coding Skills: An Industrial Report. |
| Authors | Davrondzhon Gafurov, Arne Erik Hurum, and Martin Markman. |
| Year of publication | 2018. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | All data are presented in this study. |
| DSL Name | These data are not presented in this study. |
| Use or propose a DSL? | This study proposes a DSL. |
| DSL Features | Create automated test cases with or without parametrized data. (English-like) |
| Which DSL focus domain? | In this study is presented only the application of DSL with Web applications. |
| Technologies and Notations used in DSL development | Each automated test step is implemented as a C# class and bound via regular expression. |
| DSL type | This is a Textual DSL with an editor customized. |
| Technique/approach/method to ensure coverage of the system with test cases | If it exists it is not presented in this study. Probably does not exist because it depends on the scenarios described to create the automated test cases. |
| System Under Testing (SUT) data are represented in the models and how they have represented | Data are inserted in a script or add in the table with an identifier, and this identifier can insert in the script for use parametrized data. |
| Benefits in using DSL | These studies present how benefits: Create automated test steps specified by a natural language which is understandable by a non-technical person, Saved time and better coverage, Better multifunctional teams and Negative tests. |
| Drawbacks in using DSL | Drawbacks presents are Tool limitation ( Being able to control the execution order of the Automated Test Cases), Automated test data generation and Automated test case generation (If modify the system, should modify a test case). |
| Trends in using DSL | Trends presents are: The tool could provide is an automatic suggestion of test steps while TA (Test Analyst) typing the first letters or words of the test case. Others trends are create an automation of test data generation, automation a test case generation and Tool unification it is desirable to have the same management tool for both manual and automated test cases as well as for requirements. This simplifies automatic generation of various test execution and test coverage reports. |
| Others comments about study | This is a important study because presents a industrial interest into DSLs for functional tests automation. |
---------------------------------------------

#### A07 - ACRE: An Automated Aspect Creator for Testing C++ Applications (2013)
| Data | Response |
| ---- | -------- |
| Title of Study | ACRE: An Automated Aspect Creator for Testing C++ Applications. |
| Authors | Etienne Duclos, Sébastien Le Digabel , Yann-Gael Gueheneuc , and Bram Adams. |
| Year of publication | 2013. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | All data are presented. |
| DSL Name | Does not presented this data. |
| Use or propose a DSL? | This study propose a DSL. |
| DSL Features | This functionalities of this DSL are: Find a difficult memory leak in a C++ program, NOMAD, Verify a crucial mathematical point inside NOMAD, Find possible interference bugs in NOMAD and DSL specifications directly in source code, and not affect your compilation. |
| Which DSL focus domain ? | This DSL is for C++ applications. |
| Technologies and Notations used in DSL development | This DSL use AspectC++. |
| DSL type | The DSL presented in this study is a Textual type. |
| Technique/approach/method to ensure coverage of system with test cases | Does not presented this data. |
| System Under Testing (SUT) data are represented in the models and how they are represented | For DSL use require the DSL lines describing a test aspect to start with the “////” symbol. All lines define one test aspect must be consecutive and at least one non-DSL line must separate two aspect definitions. The first line for a definition contains the name of the aspect and is defined via: //// name: AspectName. The second line contains the type of the aspect in the form: //// type: AspectType. ACRE currently supports four types of aspects: counter, logging, timing, and checking. |
| Benefits in using DSL | Developers/Testers who use this DSL do not need expertise in AOP(Aspect Oriented Programming) development. |
| Drawbacks in using DSL | ACRE has only be applied on NOMAD and Aspect definitions in the source code. |
| Trends in using DSL | Includes applying ACRE on other programs, such as ffmpeg of firefox. Create a wider range of aspect types, for example to test pre- and postconditions. Extend to generate aspects in AspectJ, to use on Java programs.  Use DSL into external files. |
| Others comments about study | This article presents ACRE: an Automated aspeCt cREator, that automatically generates testing aspects from the source code of programs under test. This study goal is to generate aspects that can be used for memory, invariant, and interference testing directly from the source code of a C++ program. |
---------------------------------------------

#### A08 - An integrated tool environment for experimentation in domain specific language engineering (2016)
| Data | Response |
| ---- | -------- |
| Title of Study | An integrated tool environment for experimentation in domain specific language engineering. |
| Authors | Florian Häser, Michael Felderer and Ruth Breu. |
| Year of publication | 2016. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | The hypotheses of the experiment only say that there is a significant difference, not which DSL is better. |
| DSL Name | This study presents two DSLs called: DSL1 and DSL2. The objective this study is a tool environment for controled experiments. |
| Use or propose a DSL? | Use. |
| DSL Features | DSL1: Create a test cases for future testers. / DSL2: Create a test cases for future testers with extensions for facilitates a creation. |
| Which DSL focus domain ? | DSL1 and DSL2: Acceptance tests for web applications. But this DSL not generates test scripts. |
| Technologies and Notations used in DSL development | The two DSLs were implemented in the environment proposed in the study. |
| DSL type | DSL1 and DSL2: Textual. |
| Technique/approach/method to ensure coverage of system with test cases | The two DSLs not presented this data. |
| System Under Testing (SUT) data are represented in the models and how they are represented | DSL1: It consists of only two predefined keywords, the keyword step, denoted by "-" and the keyword "check". The resulting documents can be used to preserve knowledge, in the form of natural language instructions, for a future human testator. / DSL2: Basically is the DSL1 with extensions for facilitates a creation and compreension the test cases. |
| Benefits in using DSL | DSL1: Allows the tester complete freedom in writing the test case and may represent a test language introduced first in a company for providing initial tool support in writing acceptance tests. / DSL2: The language DSL2, has been enriched with language extensions from the actual application domain, to allows a faster definition of tests in that language, compared to DSL1. |
| Drawbacks in using DSL | This article not present this data. |
| Trends in using DSL | This article not present this data. |
| Others comments about study | This study provides an integrated end-to-end tool environment to perform controlled experiments in DSL engineering. The tool environment is presented by means of a running example experiment comparing the time taken to create system acceptance tests for web applications in two different DSLs. This study presents a comparison between two DSLs implemented in their environment. This comparison is related to the time to write test cases using DSL1 and DSL2. |
---------------------------------------------

#### A09 - Automated model-based testing based on an agnostic-platform modeling language (2015)
| Data | Response |
| ---- | -------- |
| Title of Study | Automated model-based testing based on an agnostic-platform modeling language. |
| Authors | Concepcion Sanz, Alejandro Salas, Miguel de Miguel, Alejandro Alonso, Juan Antonio de la Puente and Clara Benac. |
| Year of publication | 2015. |
| Study objective clearly stated? | Yes.|
| Are there enough data to assess the validity of the findings? If not, what are they missing? | The study of case is not detailed and not present results of the DSL use. |
| DSL Name | This study not present a name for DSL presented. |
| Use or propose a DSL? | Propose. |
| DSL Features | Create a test project, describes SUT behaviour, describes a context for test, create tests scenarios, use data for tests present database and generate test scripts. |
| Which DSL focus domain ? | In this article presents the DSL use in web applications, but this data not is fixed. |
| Technologies and Notations used in DSL development | The abstract syntax has been implemented using Eclipse Modeling Framework (EMF), A graphical editor has been developed using Graphical Modeling Framework (GMF) and the transformation from agnostic test models to collections of specific tests for particular testing platforms is performed by using the operational QVT language (This is OMG’s standard to perform model-to-model transformations between EMF models). |
| DSL type | This is a graphical DSL, similar to traditional UML. |
| Technique/approach/method to ensure coverage of system with test cases | These data are not presented in this study but depend directly on the test scenarios described in DSL, running only the scenarios described. |
| System Under Testing (SUT) data are represented in the models and how they are represented | The main concepts managed in this package are TestProject, TestSuite and TestCaseBase. TestProject is the root for any test plan, identifying the SystemUnder-Test (SUT) to consider and grouping all the functionalities to test in the application. This element contains an undefined number of TestSuites, each of them can be described as a set of test cases which are functionally related. This TestSuite concept provides complexity to the test plan since it can contain more TestSuites and point to other structural elements, allowing the reuse of testing structures. Finally, a TestSuite - which represents a particular functionality contains the TestCaseBase concept, this is each individual test that need to be considered in the test plan. These three elements have a common superclass (StructuralTestElement) which, among other attributes, owns: information about the result of the execution of that element, annotations to customize attributes when an element is being reused, and a Context attribute to provide behavioural information as well as other kind of parameters necessary at runtime. Another attribute contains the set of requirements covered by a structural element, easing the gathering of elements affected by changes in a requirement. TestCaseBase elements are slightly different from the other structural elements since they are the ones that will provide a unique behaviour to each test. A novelty in this package is the concept of TestScenario, which is only contained by TestCaseBase elements. This concept allows to set the data that will be executed at runtime for a particular TestCaseBase, and represents a possible extension to the set of validations already defined in the TestCaseBase element. Data own a specific structure that allows to use them as a collection (valid/invalid customers), or as a kind of registers, being able to reference specific fields (e.g. name, surname, etc). |
| Benefits in using DSL | This DSL is similar to an activity diagram in a traditional UML approach. This DSL use data for tests present database. The language includes the reuse of concepts, reducing design time. This approach allows a quick starting of the testing phase, right when the development process begins with the requirements specification. The test plan can be enhanced in an iterative way as more information is obtained from the development process until it captures all the needs established. |
| Drawbacks in using DSL | Not present support to deal with changes in the SUT. |
| Trends in using DSL | Some support to deal with changes in the SUT, Increasing the available transformation engines. |
| Others comments about study | This study presents a powerful DSL for describes test scenarios, but not is validate corretly. Therefore, it is not possible to verify the applicability in intermediate users or beginners in the software testing area. |
---------------------------------------------

#### A10 - Automated testing framework development based on social interaction and communication principles (2017)
| Data | Response |
| ---- | -------- |
| Title of Study | Automated testing framework development based on social interaction and communication principles. |
| Authors | Andrei Contan, Liviu Miclea and Catalin Dehelean. |
| Year of publication | 2017. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | This study not detail validation mode and DSL applicability into real scenario. |
| DSL Name | Gherkin Language. |
| Use or propose a DSL? | Use |
| DSL Features | Describe features, implement test scenarios for each functionality, generate code structure. |
| Which DSL focus domain ? | This DSL is applied into web applications. |
| Technologies and Notations used in DSL development | This data not is presented in study. |
| DSL type | Gherkin language is textual type. |
| Technique/approach/method to ensure coverage of system with test cases | This data not is presented in study. |
| System Under Testing (SUT) data are represented in the models and how they are represented | The requirements of the software applications or the behavior of the application are defined using the former structure, where the keywords, Given, When, Then are defined as Steps. Each set of steps is parsed and executed by a specific BDD framework which transforms the business requirements into technical details, code classes and test methods. This Gherkin structure is: Scenario 1: [Title of scenario] / Given: [Context] / And: [Extra and optional details] / When: [Action taken] / Then: [Expected result] / And: [More details on the result]. |
| Benefits in using DSL | This scenario format used is proving very useful in aligning knowledge and understanding the common principles among programmers, testers and the final client. Moreover, these steps will serve as documentation for the developed application. Carvalho et al [4,5] view BDD as a documentation technique which “automatically validates that the business specifications are properly addressed by the code implemented via the connection mechanisms between the textual description and the technical implementation”. According to the same authors, BDD starts from the idea of the textual description of the requirements using keywords which mark a certain type of sentence and indicate how the that sentence will be translated during the phase of development. Similarly, Tavares et al. [3] address the implications of the BDD as an integration technique of the process of checking and validating during the design phase of the development process. Keogh [6] approaches the BDD principles from a larger perspective and questions the value of BDD throughout the entire development process, especially during the interaction between the client and the technical implementation teams. The author then carries on and claims that BDD is a way which encourages learning, interaction and conversations which may generate new ideas of implementation or testing and even offer improvement feedback. Even if the study the study in [6] does not provide a detailed list of characteristics of the BDD principle, it does manage to prove that BDD offers far more varied and extensive benefits than the simple TDD differentiation. Reuse the implementation steps, Uncoupling the sequences in sub-modules,  Ease of reading and use. |
| Drawbacks in using DSL | This data not is presented in study. |
| Trends in using DSL | Initiate several quantitative and qualitative analysis which are meant to identify the social and communication benefits which the BDD principle promotes and how this principle ultimately reflects on the quality of the delivered software. |
| Others comments about study | This work presents the implementation of an automated testing framework which also addresses the social problems. |
---------------------------------------------

#### A11 - Automated Web Testing Based on Textual-visual UI Patterns: The UTF Approach (2014)
| Data | Response |
| ---- | -------- |
| Title of Study | Automated Web Testing Based on Textual-visual UI Patterns: The UTF Approach. |
| Authors | Jingang Zhou and Kun Yin. |
| Year of publication | 2014. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | This study does not show the detailed use of DSL in the industry, whether it was with the help of a specialist, what standards existed and how they influenced the generation of possible wrong tests, and how they came up with some results. |
| DSL Name | This data not is presented. |
| Use or propose a DSL? | Propose. |
| DSL Features | The DSL presented allows users to write test scripts declaratively and generate test script. |
| Which DSL focus domain ? | To web applications. |
| Technologies and Notations used in DSL development | The DSL is an XML-based domain-specific language. |
| DSL type | This study propose a textual DSL. |
| Technique/approach/method to ensure coverage of system with test cases | This data not is presented into study. |
| System Under Testing (SUT) data are represented in the models and how they are represented | A user needs to enter a query string , then clicks the Query button to see available templates that can be deployed in a virtualization environment. Finally, the user selects one template by clicking the Rec. button in that row, after which the recommended template will be removed from the template list. Though this scenario presented into study is specific, the structure of the Web page and related interactions are common. Each test step is encoded with <event>, which has four attributes, id denotes the target (Web widget or control) involved in the interaction, name and value denote the operation performed on and the value property of the widget, respectively. Another attribute wait denotes the time needed for Web page rendering after the interaction. A tester can write a piece of script simply as a pattern of <web widget, [operation], [value], [wait]>, and UTF (Framework proposed) allows some parts of the pattern to be omitted since they have default values according to the context. |
| Benefits in using DSL | The authors experiences show UTF can greatly reduce the cost of adopting automated testing and facilitate its institutionalization. The central idea is writing scripts in a high-level abstraction to improve productivity and lower maintenance cost, and separate widget localization from scripts with design contracts between test scripts and code implementations. Decoupling test scripts from code implementation to reduce the change effects caused by the latter as much as possible. User-oriented. Making test scripts easy to read, write and maintain for all stakeholders of a system, including nontechnicians and even end users. Adopting the approach, which includes infrastructure construction and usage learning, is easy and can be afforded by most (if not all) companies and organizations. Fitting into most test scenarios and providing extension and adaptation mechanisms for those not directly supported scenarios with little effort. |
| Drawbacks in using DSL | This DSL not support to: Environment initialization, e.g., data initialization. Many test scenarios require loading a plenty of business data first, e.g., by executing SQL script files or calling some service APIs. Ah-hoc or complicated UI interactions, e.g., widget drag and drop in which we only care about the result, very specific widgets like SVG or Flash, and getting results from hardware devices, e.g., an ID-card reader. Backend assertions. Assertions on the business logic and even database states. Because the framework define patterns, anti-patterns can be easily found, generate problems into test script. Such problems are: Duplicated id values among different controls on the same page; id is blank or violates established norms or conventions. Useless DOM objects are not properly destroyed, which may lead to memory leaks. Using white spaces for layout purposes, which leads to crossbrowser problems. Wrong groups of controls with the same visible text. UTF does not provide script expression for images, thus it is not easy to judge a state change of an image, e.g., to judge whether an image of a button displays in gray when the button is disabled. Though the image comparison approach can be used, it is still inefficient. Chang et al. [12] provides image-based scripts for GUI testing, which can handle this issue well. Though UTF is browser-independent, image comparison approach is browser-dependent because different browsers have different themes or styles for presentation, which may cause much inaccuracy for images generated in a different browser environment when compared to the images in the benchmark. Not permit a reuse mechanism in the language for avoid script cloning. |
| Trends in using DSL | Experiment the DSL with a reuse mechanism in the scripting language for modules and design an advanced imagecomparison technique for cross-browser compatibility testing. In addition, tool improvement and integration are also in planning to give better experience for testers and end users. |
| Others comments about study | The article focus is propose a framework for test into web applications. Because DSL with join a UTF there are three main cost factors for UTF adoption: Cost of UTF construction. The code for core UTF functionality is nearly 10KLOC and took 3 man-months for developers familiar with Selenium WebDriver, XPath, and TestNG. Cost of specific UI framework-oriented adaptation and extension. Our experience in UTF promotions shows it only takes 5 man-days for developers familiar with HTML, XPath, and Java to adapt UTF to a UI framework like JQuery and Ext. Cost of learning the script language. According to our experience, this only needs one or two hours for testers familiar with XML. |
---------------------------------------------

#### A12 - Evolving the ETSI Test Description Language (2016)
| Data | Response |
| ---- | -------- |
| Title of Study | Evolving the ETSI Test Description Language. |
| Authors | Philip Makedonski, Gusztav Adamis, Martti Kaarik, Finn Kristoffersen, and Xavier Zeitoun. |
| Year of publication | 2016. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | All data is presented in this study. |
| DSL Name | Test Description Language (TDL). |
| Use or propose a DSL? | Use. |
| DSL Features | The TDL is intended for the design, documentation, and representation of formal test descriptions for black-box testing following a scenario-based approach describing interactions with the System Under Test (SUT). Test objectives derived from requirements may be attached to different scenarios or even to parts of a scenario. The scenarios are then used as basis for deriving and automating tests. TDL can also be used for the representation of test sequences derived from MBT tools, system simulators, or traces from test execution runs. Domain specification concepts such as abstract events and entities, as well as reusable event occurrence templates, structured test objectives containing event occurrence sequences for initial conditions, expected behaviour, and final conditions, event occurrence specifications containing entity references, event references, event occurrence arguments, and time constraints, extended data specification for literal data used as event occurrence arguments that do not require the definition of data types and data instances. |
| Which DSL focus domain ? | Systems Telecommunications, automotive, aerospace and healthcare. |
| Technologies and Notations used in DSL development | Docx4j, Papyrus, Robot framework, Sirius, Xtext, the Exchange Format (XF) serves as basis for the interoperability of tools, OCL to define constraints. |
| DSL type | Concrete syntax notations may be mapped to the abstract syntax making the elements of the metamodel accessible to users by means of different representations, such as graphical, textual, tabular, tree-based, possibly targeting different levels of abstraction. |
| Technique/approach/method to ensure coverage of system with test cases | This data not presented into study. Probably not contains in native mode, because this DSL describe systems behaviour, therefore depends the sequences describes. |
| System Under Testing (SUT) data are represented in the models and how they are represented | Test configurations in TDL are composed of at least two component instances, one in the role of Tester and one in the role of SUT, with at least one connection between their gate instances. A component instance inherits the gate instances, timers and variables of the component type it conforms to. A gate instance conforms to a gate type which specifies the data that can be used in interactions over gate instances of that gate type. The Test Behaviour package defines the concepts necessary for the specification of behaviour. These include atomic behaviours, such as interactions for exchanging data between gates of component instances, local or global actions, references to other test descriptions, as well as explicit verdict assignments. Compound behaviours, including conditional, alternative, repeated, interrupt, and default behaviour, are used to group atomic behaviours. The Time package in TDL contains concepts for the specification time operations, time constraints, and timers. Time in TDL is global and progresses monotonically in discrete quantities. TDL offers time operations including Wait and Quiescence, which are used to delay the execution or ensure that no interactions occur in the gates of a component instance in the role of Tester. Timer operations (Start, Stop, Timeout) operate on component instance timers. |
| Benefits in using DSL | The decomposition of TDL into a multipart standard has the advantage that tool vendors and users can decide which parts they want to conform to. The data concepts in TDL are abstract symbols that can be related by means of data element mappings to concrete data representations stored in external resources, such as TTCN-3 or Extensible Markup Language (XML) documents. Existing UML profile for the language (UT4TDL). |
| Drawbacks in using DSL | In this DSL not possible test tools reuse and generate executable test. |
| Trends in using DSL | Map DSL to TTCN-3 and adapt of DSL to specific testing needs, such as security and performance testing. |
| Others comments about study | This study tells the story of the evolution of TDL from its conception. Test Description Language (TDL) has been developed by European Telecommunications Standarts Institute (ETSI) for bridges the gap between declarative test purposes and imperative test cases by offering a standardised language for the specification of test descriptions. DSL site and related studies: Tdl. http://tdl.etsi.org. Accessed 25 February 2019. |
---------------------------------------------

#### A13 - From Simulation Data to Test Cases for Fully Automated Driving and ADAS (2016)
| Data | Response |
| ---- | -------- |
| Title of Study | From Simulation Data to Test Cases for Fully Automated Driving and ADAS. |
| Authors | Christoph Sippl, Florian Bock, David Wittmann, Harald Altinger, and Reinhard German. |
| Year of publication | 2016. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | This study not presents DSL use into real scenario. |
| DSL Name | This data not is presented into study. |
| Use or propose a DSL? | Use. |
| DSL Features | This textual DSL can directly use syntax and semantics of the situation catalogue and the system requirements for describes test cases. |
| Which DSL focus domain ? | Fully Automated Driving and ADAS (Advanced Driver Assistance Systems). |
| Technologies and Notations used in DSL development | This data not is presented into study. |
| DSL type | This is a Textual DSL. |
| Technique/approach/method to ensure coverage of system with test cases | To ensure coverage this DSL uses simulation data to create test cases. But all possible scenarios are not covered. |
| System Under Testing (SUT) data are represented in the models and how they are represented | Using the extracted descriptions and the system requirement, the test cases for all relevant objects of the situation can be generated automatically. This data are inserts directly into test cases. |
| Benefits in using DSL | The advantage of this approach (Using DSL for create test cases) is the maintenance of readability for humans and the use of standards already specified. Using DSLs, situations can be presented in a formal and textual way, understandable by humans and linked to system requirements. |
| Drawbacks in using DSL | The concept presented derives test cases, but no actual test oracle. Comparison of system behavior with extracted test criteria may be potentially automated, but will not be considered. Another problem that needs to be addressed is how an automated valuation method can be configured. To this day, a human testing specialist needs to assess each situation. A first implementation of a test oracle can be to define a past test case, avoiding a collision with other objects and not generate test scripts. |
| Trends in using DSL | Exact definition of  occupancy probability and its parameterization, other parameters, such as traffic rules violation and atypical behavior, will be included to cover more specific developer requirements and get a more detailed classification of the execution structure of the situation. An formal and abstract description capable of constructing the situation catalog and using a DSL to automatically link the requirements and derive the executable test cases. |
| Others comments about study | In this paper are presented a new concept on deriving test cases from simulation data and outline challenging tasks when testing and validating fully automated driving functions and Advanced Driver Assistance Systems (ADAS). The main type of artifact in this study case are the test cases extracted from situations, which can be used in manual and automated system tests. |
---------------------------------------------

#### A14 - Integrating Requirements Specification and Model-Based Testing in Agile Development (2018)
| Data | Response |
| ---- | -------- |
| Title of Study | Integrating Requirements Specification and Model-Based Testing in Agile Development. |
| Authors | Dalton N. Jorge, Patrícia D. L. Machado, Everton L. G. Alves, Wilkerson L. Andrade. |
| Year of publication | 2018. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | The participants number not represent all population. |
| DSL Name | Claret |
| Use or propose a DSL? | Propose |
| DSL Features | Describe use cases, pre and post conditions, alternatives flows and exceptions flows, test generation with toolset. CLARET tool compiles the use case specifications for generating: i) TGF test models for MBT and ii) RE Docs for communication with stakeholders in the RE process. |
| Which DSL focus domain ? | This study presents as industrial applications, the DSL generates tests for the LTS-BT tool that is used to test embedded systems. |
| Technologies and Notations used in DSL development | Extended Backus-Naur Form (EBNF), It can be considered a metalanguage because it is a language to describe other languages. |
| DSL type | Claret is a Textual DSL. |
| Technique/approach/method to ensure coverage of system with test cases | In the MBT flow, from (validated) TGF models, test cases can be generated using the LTS-BT tool. LTS-BT can generate test cases extracting paths from TGF models using a Depth-First Search (DFS) algorithm based on coverage criteria and also test suite reduction strategies. |
| System Under Testing (SUT) data are represented in the models and how they are represented | CLARET has structure and syntax containing the main fields required by a use case document (systemName, usecase, actor, preCondition, postCondition, basic, alternative, and exception). All fields are aligned with the UML use case definition, minimizing the learning curve of CLARET also has similarity with JSON syntax. |
| Benefits in using DSL | Allows the creation of use case specifications using natural language to be used as central artifacts for both RE (Requirements Engineering) and MBT(Model-Based Testing) practices. Can document use cases in a cost-effective way. CLARET use cases are easy to read and write. Can generate RE documents in different formats. CLARET toolset exports formatted documents according to a template defined by industry partners. Generated test cases can be exported in an XML format accepted as input by Testlink. |
| Drawbacks in using DSL | Keeping RE documents updated requires considerable effort, One of the challenges presented to introduce the CLARET notation for requirements specification is the lack of sufficient experience of the participants on writing requirements, especially use cases. As RE is not an established practice in the agile community, developers may invest most of their training time on improving their programming and testing skills. |
| Trends in using DSL | In this case provide guidelines for building expressive CLARET artifacts. As the steps of CLARET use cases are described by using NL, their expressiveness might vary according to aspects such as the experience of who is writing them. |
| Others comments about study | In this study,  presents cooperation with industry partners. This study presents EBNF Production Rules the Claret language. |
---------------------------------------------

#### A15 - Legend: An agile DSL toolset for web acceptance testing (2014)
| Data | Response |
| ---- | -------- |
| Title of Study | Legend: An agile DSL toolset for web acceptance testing. |
| Authors | Tariq M. King, Gabriel Nunez, Dionny Santiago, Adam Cando, and Cody Mack. |
| Year of publication | 2014. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | There is no empirical analysis or study related to the applicability of DSL, not just an example. |
| DSL Name | 2014. |
| Use or propose a DSL? | Use. |
| DSL Features | The DSL Contains: (1) Abstract Test Commands – a set of action and assertion commands, which apply input to and validate the output of the system under test respectively; (2) Application and Configuration Models – object-oriented abstractions of the web UI, along with reusable test operations called macros, named using domain terminology; and (3) Test Automation Tools and Frameworks – programs and libraries for interacting with the UI and persistent storage of the system under test (Similar with Gherkin syntax). The DSL compiler that supports
the execution and debugging of automated tests. |
| Which DSL focus domain ? | This DSL presents focus into Web Acceptance Tests. |
| Technologies and Notations used in DSL development | This data not is presented in this study. |
| DSL type | The DSL presented is Textual. |
| Technique/approach/method to ensure coverage of system with test cases | The User Story can relationship with DSL script for traceability, but not present other coverage mode. |
| System Under Testing (SUT) data are represented in the models and how they are represented | Any data values specified in tests may be replaced with formal parameters defined by prefixing a parameter name with the @ symbol, e.g., @username. The actual values used in parameterized tests are maintained in the Data Manager window. |
| Benefits in using DSL | The benefits are presented in general mode: DSLs provide stakeholders with a common vocabulary for describing application elements and behaviors. Using a common language helps to improve communication in software projects, and reduces the probability of errors that may arise due to misunderstandings between stakeholders.  |
| Drawbacks in using DSL | This data not is presented in this study. |
| Trends in using DSL | Database interaction. |
| Others comments about study | This study describe Legend, a toolset that leverages domain-specific language to streamline functional testing in agile projects. Define Macros, Macros are reusable, user-defined test commands that may have data associated with them. |
---------------------------------------------

#### A16 - LiFT: Driving Development Using a Business-Readable DSL for Web Testing (2010)
| Data | Response |
| ---- | -------- |
| Title of Study | LiFT: Driving Development Using a Business-Readable DSL for Web Testing. |
| Authors | Robert Chatley, John Ayres and Tom White. |
| Year of publication | 2010. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | All data is presented in this study. |
| DSL Name | This data not is presented in study. |
| Use or propose a DSL? | Propose. |
| DSL Features | Create test scripts. |
| Which DSL focus domain ? | Web Applications. |
| Technologies and Notations used in DSL development | The DSL presented is a domain-specific language embedded within JAVA and use JUnit, HtmlUnit for define and run created tests. |
| DSL type | This is a Textual DSL. |
| Technique/approach/method to ensure coverage of system with test cases | This data not is presented, but probably not contains because depends of the test cases described. |
| System Under Testing (SUT) data are represented in the models and how they are represented | The SUT data are inserted directly into test scripts using the DSL. The insertion is similar with JUnit Tests. |
| Benefits in using DSL | Can write automated tests that read almost like natural language, allowing business requirements to be expressed very clearly. This allows development to be driven from tests that are created by developers and customers together, helping give all stakeholders confidence that the right things are being tested. This makes it easy to match tests again customer requirements as it is possible for the customer to validate the tests that have been written to check that they are testing the behaviour that they expect, before the implementation is started. |
| Drawbacks in using DSL | The converting from a more procedural style to the more declarative literate style was difficult for some developers in the case study. |
| Trends in using DSL | Investigate the possibility of translating the framework to another language and enable other domains to be tested. Up to now the DSL have focussed on the domain of web applications, but it may be possible to reengineer the tool set to allow different drivers to be plugged in, and the syntax extended to fit different domains. Then could maybe support testing desktop GUI applications, XML web services, and other data formats such as flat files or spreadsheets. |
| Others comments about study | This scripts createds by DSL are very similar to JUnit. |
---------------------------------------------

#### A17 - Modbat: A Model-Based API Tester for Event-Driven Systems (2013)
| Data | Response |
| ---- | -------- |
| Title of Study | Modbat: A Model-based API Tester for Event-driven Systems. |
| Authors | Cyrille Artho, Armin Biere, Masami Hagiya, Eric Platon, Martina Seidl, Yoshinori Tanabe, and Mitsuharu Yamamoto. |
| Year of publication | 2013. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | Yes, all data is presented in this study. |
| DSL Name | This data not is presented in this study. |
| Use or propose a DSL? | Propose. |
| DSL Features | Supports non-determinism both in the specification (to simulate faults or non-deterministic events) and in handling the resulting SUT behavior (to handle faults or exceptions). It is, to authors knowledge, the only tool both supporting non-determinism and exceptions as primary constructs. Insert pre-conditions. |
| Which DSL focus domain ? | Event-driven or input/output-driven systems (Online and Offline). |
| Technologies and Notations used in DSL development | This notation is designed as an embedded DSL on top of the Scala programming language and has compatibility with Java and Java PathFinder . |
| DSL type | This DSL is Textual type. |
| Technique/approach/method to ensure coverage of system with test cases | The study not present this data it only argues that the approach to test case derivation uses only one random seed as a persistent state. |
| System Under Testing (SUT) data are represented in the models and how they are represented | This language describes the transitions of a system using the extended finite state machine model by inserting the values or variables that will be used for assertion directly in the DSL. |
| Benefits in using DSL | Compared to other tools, Modbat’s notation is more concise. Modbat supports JUnit style test code generation or a stand-alone format that uses its own test harness. |
| Drawbacks in using DSL | Requires knowledge of Finite State Machines. The choice of appropriate model states and variables at the right level of abstraction requires experience and precise reasoning about the system specification. |
| Trends in using DSL | Investigate coverage-based approaches in a way that even splits large sets of tests into small pieces and integrate Modbat with other tools to generate test data and consider the exhaustive search for finite models. |
| Others comments about study | Mobat use EFSM for describe SUT behaviour. Domain specific language that supports state machines and exceptions as first class constructs. This model notation also handles non-determinism in the system under test, and supports alternative continuations of test cases depending on the outcome of non-deterministic operations. Modbat loads the compiled model and tests it against the SUT. Normally, Modbat runs in the normal Java Virtual Machine (JVM), and executes test cases online against the test specification. Failed tests are reported and can optionally be written to a Java or Scala source file as unit tests.  |
---------------------------------------------

#### A18 - Model-Based Test Case Generation for Web Applications (2014)
| Data | Response |
| ---- | -------- |
| Title of Study | Model-Based Test Case Generation for Web Applications. |
| Authors | Miguel Nabuco and Ana C.R. Paiva. |
| Year of publication | 2014. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | All data are presented in this study. |
| DSL Name | PARADIGM. |
| Use or propose a DSL? | Propose. |
| DSL Features | Capture id, images and cordinates related UI elements and build GUI test models based on UI patterns, test case generation tool that builds test cases from PARADIGM models and a test case execution tool to execute the tests, analyze the coverage and create reports. |
| Which DSL focus domain ? | PARADIGM is used to test web and mobile applications, but it can be expanded to test desktop applications. |
| Technologies and Notations used in DSL development | This data is not presented only as PARADIGM uses Selenium libraries in its core and Sikuli API. |
| DSL type | This is a Graphical DSL. |
| Technique/approach/method to ensure coverage of system with test cases | DSL uses depth algorithms to generate test sequences to ensure coverage. |
| System Under Testing (SUT) data are represented in the models and how they are represented | Each UI pattern instance may have multiple configurations (for example, for a login test pattern this includes the set of usernames and passwords used). There are two types of configurations: Valid and Invalid. An Invalid configuration is one that simulates an erratic behavior of the user (for example, inserting wrong username and password for a Login UI test pattern, or insert letters in a text box that only accepts numbers). This data are inserted into DSL. In PARADIGM-ME, the tester build the web application test model, by creating the respective UITPs and joining them with connectors. These connectors define the order that the UITPs will be performed. Then, the tester has to configure each UITP with the necessary data (input data, pre-conditions, and checks). To perform the tests, it is necessary to establish a mapping between the model UITPs and the UI patterns of the web application to be tested. This will allow the test execution module to know which web elements to interact with that corresponds to a certain UITP described in the model. For mapping the Login UI Pattern of the Tudu model, the user must relate the login (and password) of the model with the login (and password) text box within the application under test by clicking on it. PARADIGM-ME will save the following information from the user clicks: Text boxes ID’s — the ID property of text boxes.– Images — The image of the authentication form. This is saved through Sikuli and is used when the tool is not able to identify the object by its ID. – Area coordinates — The coordinates of the object. When the two previous methods fail, the tool uses the coordinates in order to interact with the web object. Filter may be applied to reduce the number of test cases. |
| Benefits in using DSL | Provide better coverage, finding more bugs. Distributing Test Suites - Since the test process can be configured in order to generate different test suites, it is possible to spread different test suites through different workstations and run tests concurrently and in less time. - Easier debugging - If a critical error occurs that may stop the execution of the testing program altogether, it is easy to see which element or configuration caused that error. All the information is stored so that the user can replay the steps even manually. Also, as the results are updated after each Test Path, there is no need to run all the selected tests again in case of error. |
| Drawbacks in using DSL | This data not is presented in study. |
| Trends in using DSL | Create a broader set of filtering options, test strategies and test coverage statistics. |
| Others comments about study | models based on UI patterns; PARADIGM-ME - A modelling and testing environment to support the building of test models; PARADIGM-TG - A test case generation tool that builds test cases from PARADIGM models; PARADIGM-TE - A test case execution tool to execute the tests, analyze the coverage and create reports; A PARADIGM model has two mandatory nodes: an Init and an End node (where the model begin and ends respectively). Between these two nodes, there are several types of elements present: UITPs, Groups and Forms. Each UITP (Element) contains a specific ID, a number that identifies the element in the model. Forms and Groups are used to structure a model. A Group contains a set of UITPs that can be performed in any order and also be optional. A Form contains a PARADIGM model inside it. It is used for structural reasons, to simplify the view and modeling of different sections of a web application.  A PARADIGM model, after being flattened, can be seen as a graph that starts in Init and finished in End and has nodes in between that are only UITP. So, the next step required for the test case generation is to calculate all possible paths within that graph. Considering that a model contains x different branches, y elements that can be performed in any order and z optional elements, the number of total paths generated will be: TestPaths = (2^z * xy)!. In case the model generates too many test paths for the available resources or if the testing goal is to test a single component and not the whole web application, a path filter component was implemented to reduce the number of Test Paths generated. The path filter will restrict the number of test paths generated based on three simple conditions: Cycles — A Test Path can have cycles, i.e., a sequence of elements that can repeat itself multiple times. It is possible to reduce the number of Test Paths created by limiting the number of times each cycle is performed. – Mandatory and Exclusion Elements — If the tester wants to test a certain feature or a certain workflow that can only be reached following a certain path, he can explicitly define the mandatory and exclusion elements. By excluding one element (or one sequence of elements), every Test Path that contains that element will not be generated. Also, by excluding an element other elements may be automatically excluded. – Random — The tester can also define a maximum number of Test Paths to be randomly generated. These Test Paths may already be filtered by the two conditions described above, so this is the last condition to be applied. After the initial Test Path Filtering, each Test Path must be decomposed in multiple test cases. One element can contain multiple configurations. A Login element can contain valid and invalid configurations and each one of these can lead to different outcomes. Therefore, each configuration must generate a different test case. Considering a Test Path with x elements, each with yx configurations, the total number of Test Cases generated will be: Tc = yx * yx−1 * ... * y1. The tree is then traveled using a depth-first search algorithm. An iterator starts from the tree root node and follows one branch until the end. Then, it marks the last node visited, saves the branch as a test case and starts again from the beginning, never traveling into the nodes already marked as visited. The metrics applied in the filter are the following: – Specific configurations — If the tree is filtered so that only test cases with specific configurations are considered, the number of test cases to be performed can drastically reduce. If it is specified that only valid logins are of interest, the total number of test cases drops from 4 to 2, decreasing 50%. The modelling tool provides enough flexibility so that the tester can generate test cases for the specific components he wants to test.- Random — As with the Path Filtering, the tester can also specify a number of test cases to be randomly chosen from the total set.- Default Strategy – This strategy generates all test paths, but only performs N test cases per each test path (N is defined by the user). – All Invalids Strategy – The goal of this test strategy is to test all invalid configurations of all the elements, to find erratic behaviors in the application under testing. So, this strategy generates one test case for each invalid configuration defined. – Random Strategy – This strategy picks a random test case from a random test path and runs it. Then it picks a random test case again. This cycle will continue, until the user stops the program execution. |
---------------------------------------------

#### A19 - On the Industrial Applicability of TextTest: An Empirical Case Study (2015)
| Data | Response |
| ---- | -------- |
| Title of Study | On the Industrial Applicability of TextTest: An Empirical Case Study. |
| Authors | Emil Alegroth, Geoffrey Bache and Emily Bache. |
| Year of publication | 2015. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | All data are presented. |
| DSL Name | This data not is presented in this study. |
| Use or propose a DSL? | Propose. |
| DSL Features | Ensures high understanding, DSL defined actions can also be grouped to create more advanced events. |
| Which DSL focus domain ? | Java and Python based applications. |
| Technologies and Notations used in DSL development | This data not is presented. |
| DSL type | Textual type. |
| Technique/approach/method to ensure coverage of system with test cases | This DSL not ensure coverage. |
| System Under Testing (SUT) data are represented in the models and how they are represented | The UI map serves as an intermediary layer that connects interactions with GUI components, identified through component properties such as ID or label, with user-defined actions written in natural language. As an example, the map of the user interface may include a translation of the formal action "click <button =" start ">" for the DSL notation "Start processing". |
| Benefits in using DSL | High script readability. |
| Drawbacks in using DSL | This DSL not ensure coverage. |
| Trends in using DSL | This data not is presented in this study. |
| Others comments about study | Every time a new script is recorded, the recorder will try to link the formal actions of the new script to already specified DSL notations, mitigating the need for manual “refactoring” of scripts. |
---------------------------------------------

#### A20 - Photon: A Domain-Specific Language for Testing Converged Applications (2009)
| Data | Response |
| ---- | -------- |
| Title of Study | Photon: A Domain-Specific Language for Testing Converged Applications. |
| Authors | Anne Miller, Balaji Kumar and Anukul Singhal. |
| Year of publication | 2009. |
| Study objective clearly stated? | True |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | This study is deprecated due to the evolution of the telephone service since 2009. |
| DSL Name | Photonese. |
| Use or propose a DSL? | Propose. |
| DSL Features | Define test scripts. |
| Which DSL focus domain ? | Converged Applications. |
| Technologies and Notations used in DSL development | For the current implementation of Photon, the Ruby scripting language was chosen. |
| DSL type | Textual type. |
| Technique/approach/method to ensure coverage of system with test cases | This data not is presented. |
| System Under Testing (SUT) data are represented in the models and how they are represented | The Photon Testcase composer must create a separate class for each Testcase definition. Each Testcase class must inherit from Photon::Testcase, and must define the following methods: * initializeTestcase: Any initial setup, including assigning Resources in the resources Array argument to instance variables for ease of use within the runTestcase method;  * runTestcase: This method should consist of a series of statements which execute common actions on the Resource(s) which the Testcase was passed in its initialize method; *  reportTestcaseResults: This method should be used to parse the results of the common actions in the runTestcase method, and uniquely define the success or failure of the Testcase; * class method getRequiredResourceMaps: This method is called by the TestcaseManager in order to check out the Resources which are needed by the Testcase. Because each Testcase will require a unique combination of Resources, each class must define this method separately; * class method getRequiredParameters: This method is called by the TestcaseManager in order to check what parameters are required by the Testcase. Because each Testcase will require a unique combination of Parameters, each class must define this method separately. Testcases which do not require any parameters are not required to define this method. |
| Benefits in using DSL | Because the DSLs is based into Ruby: Lightweight, interpreted, Easy to learn, Available on all major platforms, Object-oriented and Strong open source user community. |
| Drawbacks in using DSL | No guarantee that test cases will be executed in order. |
| Trends in using DSL | This data not is presented. |
| Others comments about study | This study does not fully describe the DSL Photonese used. |
---------------------------------------------

#### A21 - Test automation of a measurement system using a domain-specific modelling language (2016)
| Data | Response |
| ---- | -------- |
| Title of Study | Test automation of a measurement system using a domain-specific modelling language. |
| Authors | Tomaž Kos, Marjan Mernik, Tomaž Kosar. |
| Year of publication | 2016. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | All data are presented. |
| DSL Name | Sequencer. |
| Use or propose a DSL? | Use. |
| DSL Features | Test assertions, Definitions of expected values, and Test-reports. Sequencer is a DSML similar with activity diagram.  |
| Which DSL focus domain ? | JUnit for JAVA or the DUnit for Delphi users. |
| Technologies and Notations used in DSL development | Sequencer, as other DSMLs, is developed using a metamodel based into studies: Model-driven development: a metamodeling foundation, A configurable visual programming environment: a tool for domainspecific programming, A domain-specific language for context modeling in context-aware systems. Unit testing is usually connected with the JUnit testing framework (JUnit) and DUnit or Delphi could also be used in Sequencer. |
| DSL type | This is a Graphical DSL. |
| Technique/approach/method to ensure coverage of system with test cases | The domain test engine transforms those test-cases into execution models and processes them in the same order as the test-cases were defined by the end-user. |
| System Under Testing (SUT) data are represented in the models and how they are represented | To concept definition, the notation needs to be defined within the Sequencer. Building blocks, visual representations, are assigned to constructs. They are divided into shapes and connections (relationships between concepts). In Sequencer, each shape consists of a different colour, size, and form (e.g., rectangle, diamond, and ellipse), whilst the connection is fixed and has a unique form (a line with an arrow). Each shape belongs to exactly one building block. Each building block represents an action to be executed. The execution begins in the starting building block (marked with a circle) and continues with the connected building block. |
| Benefits in using DSL | The domain experts can create testcases within SeTT for each part of the measurement system, in order to check and evaluate its behaviour. The measurement concepts in Sequencer are problem independent which makes the Sequencer useful within different fields (e.g., automotive, aerospace, transportation, industrial, and civil engineering). |
| Drawbacks in using DSL | Test-cases could be written after the generated code. However, these would be feasible only for programming engineers, not for domain engineers without programming skills. Not supports automatic test generation with data and control coverage guarantees. |
| Trends in using DSL | To provide support automatic generation of tests. |
| Others comments about study |  |
---------------------------------------------

#### A22 - Test descriptions with ETSI TDL (2018)
| Data | Response |
| ---- | -------- |
| Title of Study | Test descriptions with ETSI TDL. |
| Authors | Philip Makedonski, Gusztav Adamis, Martti Kaarik, Finn Kristoffersen, Michele Carignani, Andreas Ulrich and Jens Grabowski. |
| Year of publication | 2018. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | All data are presented in this study. |
| DSL Name | TDL. |
| Use or propose a DSL? | Use. |
| DSL Features | TDL is designed as a domain specific language for testing, consisting of a standardised abstract syntax (meta-model) and concrete syntaxes for textual specification, graphical design, and model exchange between tools. Derive executable and concrete tests. Constraints on the concepts and their relationships which formally define the static semantics of the language are formalised by means of the Object Constraint Language (OCL). The TDL Exchange Format (TDL-XF) serves as basis for the interoperability of tools. Define time between actions into test script. The textual part also takes up the notion of Given–When–Then from BDD-style development. Domain specification concepts such as abstract events and entities, as well as reusable event occurrence templates, Structured test objectives containing event occurrence sequences for initial conditions, expected behaviour, and final conditions, Event occurrence specifications containing entity references, event references, event occurrence arguments, and time constraints, Extended data specification for literal data used as event occurrence arguments that do not require the definition of data types and data instances. |
| Which DSL focus domain ? | This data is not displayed. Just that: With a test description set generated manually or automatically from other system development artifacts, a test generator can be used for refinement of executable tests in a given test language such as TTCN-3 or a language general-purpose programming such as Java, C # or Python. |
| Technologies and Notations used in DSL development | Eclipse and associated technologies were chosen as the base platform. At the core of the Eclipse modelling platform is the Eclipse Modelling Framework (EMF). The EMF provides the necessary facilities for model serialisation and deserialization based on XMI. These facilities were configured to work with XMI documents that are compliant with the TDL-XF.  The semantic rules that are defined in the TDL standard as OCL constraints were specified as an add-on which can be applied to the model instances as needed. The Epsilon Validation Language (EVL) provides means for the implementation of add-on constraints and extends the capabilities of OCL. The Eclipse Graphical Modelling Framework (GMF) links EMF modelling capabilities with graphical editing. The Sirius project utilises GMF and allows the declarative definition of diagram viewers and editors as opposed to code generation. Sirius was chosen as an implementation platform to avoid the maintenance overhead that comes with code generation. The labels related to data use in the specification exhibit a more complex structure than most other labels. For the realisation of these labels, an Xtext-based serialisation. Xtext is a framework for developing textual languages on top of EMF. The export of structured test objectives into tables in Word documents relies on facilities from the Docx4j4 library providing an Application Programming Interface (API) for manipulating Word documents. The implementation of the UP4TDL (UML Profile) as well as supporting editing facilities was realised on top of Papyrus. Papyrus provides a graphical editor and an extensible framework for working with UML models. It was customised with three new kinds of diagrams in order to allow users to create graphical representations of UML models applying UP4TDL with dedicated editing facilities. |
| DSL type | Graphical, textual, tabular, treebased, targeting different levels of abstraction. |
| Technique/approach/method to ensure coverage of system with test cases | Checks through the exchange of specified messages. |
| System Under Testing (SUT) data are represented in the models and how they are represented | The specification of a TDL test description requires three major parts: (1) data and data type specification, (2) test configuration specification, and (3) test behaviour specification. These parts can be grouped and organised in packages. Additionally, time-related aspects can be expressed in TDL by means of different concepts. Data elements in TDL are abstract symbols that can be related to concrete data representations by means of data element mappings. The concrete data representations may be stored in external resources, such as TTCN-3 or XML documents, which are referenced by means of data resource mappings. The defined data elements can be referenced in various contexts of a test configuration or within test behaviour. Test configurations in TDL are composed of at least two component instances, one in the role of Tester and one in the role of SUT, with at least one connection between them. An example for a test configuration defaultTC is shown in Fig. 5. A component is defined via its component type (e.g. defaultCT) which contains at least one gate (e.g. g) of a given gate type (e.g. defaultGT). Gates enable the communication between components, where the gate type specifies the data that can be used in interactions between components over gates of the gate type in question. A component type may also define additional variables or timers that are local to instances of that component type. An interaction in TDL represents an occurrence of any of the commonly used types of communications, such as exchanging messages asynchronously, calling blocking procedures, and accessing shared variables. The concrete realisation of an interaction must be addressed in the underlying test execution language. Combined behaviours, which include parallel, conditional, alternative, repeated (looping), interrupt, periodic, and default behaviour, are used to group atomic behaviours. Some of them such as parallel, conditional, and repeated behaviours are also known from UML, while others are introduced to support the needs of test specification. The behaviour is presented similar with sequence diagram UML. The time labels @T_request and @T_accept are specified to indicate the time points at which the sending of Request to the SUT port and the receiving of Accept from the SUT port do occur. |
| Benefits in using DSL | The language can also be used to represent test sequences derived from MBT tools, system simulators, or traces of test execution runs. Different levels of abstraction. The graphical representation of TDL shall resemble the graphical format of the most frequently used modelling notations in order to preserve familiarity and ensure that it is easy to learn for users. TDL graphical representation was aligned with UML. TDL are mapped to TTCN-3 constructs such that the dynamic behaviour of the TDL specification is preserved in the resulting TTCN-3 specification. The decomposition of TDL into a multi-part standard has the advantage that tool vendors and users can decide which parts they want to conform to. Exists a UML profile that maps the TDL DSL (UP4TDL). TDL enables test engineers to focus on the task of describing the test scenarios that cover the given test objectives, rather than work their way through to produce executable tests on a specific test execution framework. It also helps to make test specifications easier to review by non-testing experts. The creation of test specifications is still a major step in the development of software systems and enforced by BDD and other agile practices in industry as well as in standardisation processes. TDL fits into this context and offers a way forward to improve the overall productivity and quality of test development. |
| Drawbacks in using DSL | It does not primarily support security and performance testing in the field of information and communication technology. |
| Trends in using DSL | Link these concepts with the Modelling and Analysis of Real-Time Embedded Systems.A next step is to identify and catalogue the requirements for the adaptation of TDL to mainly security and performance testing in the information and communications technology domain in order to evolve the language according to practical needs. |
| Others comments about study | The focus of TDL is mainly on functional conformance and interoperability testing of applications in standardisation and industry. The TDL is intended for the design, documentation, and representation of formal test descriptions for system testing following a scenario-based approach describing interactions with the SUT (black-box testing). The TDL-XF specifies production rules for deriving a TDL XMI Schema from the TDL-MM, as well as production rules to derive a TDL XMI document from the serialisation of a TDL model instance. |
---------------------------------------------

#### A23 - Test process improvement with documentation driven integration testing (2014)
| Data | Response |
| ---- | -------- |
| Title of Study | Test process improvement with documentation driven integration testing. |
| Authors | Florian Häser, Michael Felderer and Ruth Breu. |
| Year of publication | 2014. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | Not has validation the study. |
| DSL Name | These data are not displayed, only in the example described as Test-DSL. |
| Use or propose a DSL? | Use. |
| DSL Features | Reporting of test activities using a DSL, Describe precondition and postconditions. In addition describe test flows. |
| Which DSL focus domain ? | This data not is presented. |
| Technologies and Notations used in DSL development | The language is rooted in three bases. The core of the language is based on previous work of the authors [12], [13] a domain specific test language for service-oriented-systems. Furthermore the success and stability of TTCN-3 [4] and its ability to clearly define components and their interfaces textually was a decisive factor for including those language concepts. Because of the clearly defined and described artifacts of U2TP [6] and its great tool support, also in the open source world, made it an other basis for the test language. The language will have a one-to-one mapping to the U2TP allowing the use of existing tools and tool chains. |
| DSL type | Textual. |
| Technique/approach/method to ensure coverage of system with test cases | This data not is presented. |
| System Under Testing (SUT) data are represented in the models and how they are represented | In the header of the DSL, test meta-data is defined. Ref can be used to link the test case to a certain task in the issue management system enabling traceability. To each test a certain test configuration has to be applied not only for documentation purposes, but also as an input for the evolutor and later automation. As in its initial evolution the test documentation & report serves as documentary test report the start of test activity has to be logged. Usually each test case involves one or more actors which can be enumerated. The precondition can be used to describe in which state the system under test should be in order for the test to be performed. In the postcondition the expected outcome or state of the system has to be indicated. After specifying all the boundary conditions the actual test is done on the system under test and logged in the documentation & report, which is done in the process flow. Each execution step is indicated with a leading dash followed by a small descript. |
| Benefits in using DSL | Domain specific languages are already used successfully in the system and acceptance testing levels, making it a good candidate for using them also on the integration testing level. A textual modeling language has been chosen, because it enables to mix formal and in-formal elements in various degrees. Moreover, it allows to embed the language of the real domain. In addition, it is highly readable, easily storeable and versionable. It is notable, that in the end test documentation and test specification are expressed using the same language. Furthermore with such a language arbitrary test-case generation can enabled. Its big benefit is to have a storeable test report, that can be used to prove something at a later time or for communication with other stakeholders, such as developers, which are fixing a fault based on the report. In addition it can be of use, when the system changes after a while, when searching for suitable test scenarios. |
| Drawbacks in using DSL | No support non-functional requirements, as this is a very crucial aspect in integration testing. |
| Trends in using DSL | This data not is presented. |
| Others comments about study | The presented approach is based on a textual domain specific language that is able to evolve over time. This is done by analyzing the test descriptions and reports automatically with machine learning techniques as well as manually by integration testers. Often recurring test steps or used components are integrated into the test language, making it specially tailored for a specific organization. For each test step implementations can be attached, preparing it for the next iteration. With more test cycles an increasing number of test reports is being collected in the model repository, the evolution of the test language can be performed using machine learning techniques and the aid of the test specialist. The core of the language is based on previous work of the authors.  Its primary purpose is to be a digitally storeable test report which is human interpretable. With each iteration those parts become more and more formal, having a machine interpretable artifact in the end, allowing automatic execution of such test documentation and reports. |
---------------------------------------------

#### A24 - The MIDAS Cloud Platform for Testing SOA Applications (2015)
| Data | Response |
| ---- | -------- |
| Title of Study | The MIDAS Cloud Platform for Testing SOA Applications. |
| Authors | Steffen Herbold, Alberto De Francesco, Jens Grabowski, Patrick Harms, Lom M. Hillah,Fabrice Kordon, Ariele-Paolo Maesano, Libero Maesano, Claudia Di Napoli, Fabio De Rosa,Martin A. Schneider, Nicola Tonellotto, Marc-Florian Wendland, Pierre-Henri Wuillemin. |
| Year of publication | 2015. |
| Study objective clearly stated? | True. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | Make a validation into real scenario. |
| DSL Name | DSL MIDAS. |
| Use or propose a DSL? | Propose. |
| DSL Features | The MIDAS DSL consists of the conceptual parts test planning, test design, test data, and test scheduling. Test planning: This part deals with the definition of a test context, or sub-test process (as it is called in ISO 29119). Main concepts of this part are test plan, test requirement, test context, test level and test type. Test design: This part offers concepts to describe both test design models (artifacts that are used as input for a test generator) and test cases (artifacts that represent manually or automatically derived test cases). UML Interactions are used to express test cases. Another important concept of this part are test design directives and test design strategies. They offer the possibility to deposit the chosen test design techniques (such as all transitions, pairwise testing, equivalence class testing etc.) directly within the test model in an abstract manner. Test data: Testing is mainly about data exchange between the System Under Test (SUT) and its/their environment. In a test case, data is either used to describe a stimulus to the SUT or an expected response from the SUT. For fundamental data definitions, UML already offers various ValueSpecifications. In order to specify efficient and concise test cases, these concepts are not sufficient, in particular for the definition of expected responses. Hence, the MIDAS DSL complements UML and UTP with additional ValueSpecifications realized as Stereotypes. These ValueSpecifications cover regular expressions, collections and variants thereof (such as sets, subsets, supersets etc.), and enumerated values. Test scheduling: Test scheduling enables the tester to order the respective test cases for execution according to a certain test strategy. A risk-aware scheduling could be such a test strategy. Test schedules are expressed as UML Activities within a test context. The MIDAS platform also offers a dedicated MIDAS test model to executable TTCN-3 transformation. The generation of executable TTCN-3 test scripts from UTP-based models has been previously discussed ( [12], [13]). |
| Which DSL focus domain ? | Service Oriented Architectures (SOAs) Application. |
| Technologies and Notations used in DSL development | MIDAS DSL is a domain specific language based in UML Profiles. Followed the recommendation of Bran Selic [8]. |
| DSL type | Graphical. |
| Technique/approach/method to ensure coverage of system with test cases | For SOA, formal techniques have the strongest impact on functional testing. The authors specifically combine symbolic execution and verification techniques based on Petri nets for oracle and test case generation. To generate test oracles, we mainly use inputs describing the external expected behaviour of each participant in the SAUT, the system architecture service composition (SCA) [15], and the services interfaces (in WSDL). State Charts XML (SCXML) are used to specify the behavioural models [16]. |
| System Under Testing (SUT) data are represented in the models and how they are represented | Test data: Testing is mainly about data exchange between the System Under Test (SUT) and its/their environment. In a test case, data is either used to describe a stimulus to the SUT or an expected response from the SUT. For fundamental data definitions, UML already offers various ValueSpecifications. In order to specify efficient and concise test cases, these concepts are not sufficient, in particular for the definition of expected responses. Hence, the MIDAS DSL complements UML and UTP with additional ValueSpecifications realized as Stereotypes. These ValueSpecifications cover regular expressions, collections and variants thereof (such as sets, subsets, supersets etc.), and enumerated values. |
| Benefits in using DSL |  The idea behind extreme automation using MIDAS is that the only manual task for the developer is the production of the SAUT models that, once built reduces the marginal cost of human effort to zero. |
| Drawbacks in using DSL | This data not is presented in this study. |
| Trends in using DSL | The Probabilistic Modelling use for representing uncertainty within a decision framework thanks  to its ability of modelling a complex reality with maximum  accuracy and minimum number of parameters. Expanding the functional testing to so-called evidence-based  testing, where the tests are dynamically scheduled and created  based on the test outcomes. |
| Others comments about study | At first, a pure conceptual model was designed. Afterwards, this conceptual model was realized by appropriate modeling languages. The MIDAS DSL is designed as a conglomerate of complementary UML profiles, both standardized and proprietary ones. The standardized parts of the MIDAS DSL are UML [9] and UTP [10]. All inputs and outputs are XML documents, which allows to cross reference elements from one document to another, and enables consistency checking. A user of this method will have to provide, apart from the service description (WSDL), the service component architecture (SCA) and each participant’s protocol state machine (SCXML). At least a payload (i.e. SOAP message as input data) is requested for each stimulus, to help the test generation method in inferring further input payloads for that stimulus. A test definition specifies the execution path that a test case yields, while a test sample is the associated data flow (exchanged SOAP messages along the execution path), given the stimulus payload. Different strategies are combined to generate relevant data to build the oracles for the test cases. Explored strategies are random, boundary values, and domain partitioning by analysing transfer functions (business rules in the SCXML) manipulating values across the exchanged SOAP messages. In addition, hints may be provided for test case generation, such as specific ranges of values and specific types of message. Test Scheduling: Test scheduling gives a specific order  of running to the test cases of a test suite. There is a  distinction between (i) static and (ii) dynamic scheduling.  Static scheduling is batch scheduling, which is also known  as prioritisation. Dynamic scheduling is the choice at run time  of the next test case to run. Dynamic scheduling requires the  action of an artificial agent that is able to decide at each Test  run cycle the test case to run on the basis of a decision that  takes into account the context in which the cycle is situated  and the history of the past cycles. Probabilistic Modelling: The probability theory has  proven to be one of the most promising frameworks for  representing uncertainty within a decision framework thanks  to its ability of modelling a complex reality with maximum  accuracy and minimum number of parameters. Our claim is that probabilistic inference can drive dynamic test scheduling  that improves failure seeking and troubleshooting. The Scheduler decision module follows a (model-based) probabilistic test  scheduling approach. In order to initialise and configure its  embedded inference engine, the Scheduler builds a probabilistic model (Bayesian Network, BN) of the SAUT by using the  functional hierarchical model of the SAUT, the model of the  test scenarios and the Test Suite data set. The usage-based testing part of the project aims at bringing  existing techniques for usage-based testing (e.g., [25], [26]) to  a level, where they are ready to be applied in the industry.  Usage-based testing is based on the idea to optimize the userexperienced quality [27] and, therefore, it generates and/or  selects tests that cover highly used parts of the software. In  general, usage-based testing consists of three steps: 1) obtain a usage journal;  2) create a usage profile; and  3) select/generate tests. The gathered usage data can then be handled by MIDAS  services to create a usage profile. The usage profiles are  Markov models that describe the probability of the next  SOAP message. MIDAS offers multiple ways to exploit the usage profiles.  The most important one is the automated generation of tests  through random walks. This way, MIDAS users are able to  create a test suite, where the test cases mimic the behavior of  the service’s users. The generated tests are in form of UML  interactions and compliant to the MIDAS DSL. In combination with the services for TTCN-3 generation, compilation and execution, an automated testing approach  from usage observation via over usage profile inference, test  suite generation, and test execution is possible. The scheduling  service then creates a schedule for the test cases where the  test case with the highest likelihood is executed first, then the  second highest likelihood, etc. |
---------------------------------------------

#### A25 - WebSpec: a visual language for specifying interaction and navigation requirements in web applications (2011)
| Data | Response |
| ---- | -------- |
| Title of Study | WebSpec: a visual language for specifying interaction and navigation requirements in web applications.|
| Authors | Esteban Robles Luna, Gustavo Rossi , and Irene Garrigós. |
| Year of publication | 2011.|
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | All data are presented in this study. |
| DSL Name | WebSpec .|
| Use or propose a DSL? | Propose. |
| DSL Features | Creation of WebSpec diagrams: a visual editor allows creating, modifying, and updating diagrams. The properties of the elements can be modified by selecting each item and updating the property editors in the properties view. Association with HTML mockups: taking advantage of the Eclipse framework, HTML mockups are files inside the project. The editor allows selecting an interaction and associating it with the HTML file. Association between Webspec’s widgets and HTML widgets is performed by editing the location property of Webspec’s widget. Simulation of the application: Using the previous association, the plugin opens the mockups in the Web browser and shows descriptions of what is the expected behavior. This feature has been implemented by extending the Selenium [33] communication mechanism and using a JQuery plugin [34] for showing the descriptions. Selenium test derivation: As previously shown, each diagram is transformed into a test model. Then, the plugin allows the translation of the test model into a  Selenium test. Change recording: Using the EMF observer pattern  [35], we hook on all changes that are performed in the diagram and the plugin creates a change model. The user of the plugin can set when should the plugin start recording changes and when not. When some changes are captured and the user stops recording, the change model is stored into a file for later use. Generation/Update of GWT and Seaside UI classes:  Finally, using the previously stored change model, the UI  model can be generated. Currently, the plugin allows the generation of GWT and Seaside classes and handles not only a first version of changes but also an incremental set of changes. |
| Which DSL focus domain ? | Web Applications. |
| Technologies and Notations used in DSL development | A WebSpec tool has been implemented as an Eclipse plugin using EMF [31] and GMF [32] technologies; it is currently available as an open source project. |
| DSL type | Graphical. |
| Technique/approach/method to ensure coverage of system with test cases | This data not is presented. |
| System Under Testing (SUT) data are represented in the models and how they are represented | As one of the main motivations of the language is automatic test derivation, the authors borrow the idea of generator [21] to specify properties that the application must satisfy. For example, any of the following properties  ‘‘the price of a product must be a positive number’’ or ‘‘a  valid username is a string of length between 8 and 16  composed of letters and numbers’’ can be specified using a  generator. A generator provides a simple and reusable way to describe a data set (by extension or comprehension); it can be interpreted as a function that returns a random element of the specified set. For example, a string generator configured with a minimum length of 8 and a maximum length of 16 could be used to obtain valid usernames for the aforementioned case (e.g., ‘‘administrator’’).  An interaction represents a point where the user can interact with the application by using its interface objects  (widgets). Formally, they represent the state of a Web page either when it is loaded when the user navigates to it or when it has changed as a consequence of a rich behavior. Interactions have a name (unique per diagram)  and may have widgets such as labels, list boxes, buttons,  radio buttons, check boxes, and panels. Labels define the content (information) shown by an interaction. There are two types of widgets that allow defining widgets composition: ListPanel and Panel. A ListPanel represents a repetition of the elements that it contains, and the Panel defines a simple placeholder that can contain any simple or composed widget. Interactions are graphically represented with a rounded rectangle, which contains the interaction’s name and widgets. A WebSpec diagram must have at least one starting interaction represented with dashed lines. To specify which properties must be satisfied by the application is used invariants (Boolean expressions) on the diagrams’ interactions. Every interaction (either implicitly or explicitly) defines an invariant that specifies which properties must be satisfied in the set of scenarios specified by the diagram (in case that we do not define one explicitly,  it is implicitly assumed that the invariant is true). Boolean expressions may refer to the following elements: Widgets properties: Any property of a widget that is contained in the interaction. For example, ProductDetail.productName.text refers to the text value of the productName widget and is valid if is contained in the invariant of the ProductDetail interaction. Variables: When we need to refer to a value or the property of a previous interaction in the scenario, we need to store them in variables, e.g., productName: = ‘‘ipod’’ or productName: = ProductDetail.productName.text. We refer to the value of the variables using the following syntax ${variableName} inside invariants. Generators: generators  can be referenced using the following syntax $generatorName$, e.g., productName := $prods$. Composed expressions: It is possible to compose expressions using (&&), or (||), implications (?) and negations (!). To improve the understanding of the diagrams by the different stakeholders, can associate interactions with mockups and WebSpec widgets with their concrete UI elements in the mockup. Using this association can switch between the specifications in WebSpec with an exemplary UI that will help to understand the requirements.  Mockups can be created with tools such as Balsamiq [23],  Axure [24], or plain HTML and can be developed by or with the participation of customers. The mockup shows the information that must be presented on that page: the product name, its description,  price and the links to the home and search results. Usually, the behavior of Web applications is exercised either by navigating from one page to another or by local  (interface) changes that may not involve navigation to a  new page. These behaviors are perceived by the user by changes in its browsing history or in the UI, respectively;  therefore, we will call them Interactive behaviors. On the other hand, there are behaviors that are not directly perceived by the user and are triggered as a consequence of navigating from one page to the other.  Examples of such behaviors are sending an email, charging a credit card, or even making a search in Google using the  Google’s API; these can be informally specified in WebSpec using either notes or by associating WebSpec’s elements with use cases. |
| Benefits in using DSL | It provides easy validation of requirements (for example, in acceptance tests). WebSpec is a visual language that has support for simulation helping customers visualize the requirement prior to its implementation. The diagram is constructed iteratively between the customer and the analyst by having several meetings.  Since the use of WebSpec is not tight to any particular development process, can use the techniques that are common in unified development approaches or traditional customers meetings typical of agile development approaches to building them. Their construction could be improved by using mockups and simulating the application; however, is expected with some training, the customer would be able to solely build a diagram. |
| Drawbacks in using DSL | The derivation process can still be improved by mixing the derivation process of domain and navigation classes proposed in [51], with the navigation and UI derivation process of WebSpec. |
| Trends in using DSL | Automation of the definition of reusable personalization patterns. |
| Others comments about study | WebSpec is a domain-specific language for specifying the most relevant and characteristic requirements of Web applications: those involving interaction and navigation. A WebSpec diagram defines a set of scenarios that the Web application must satisfy. It can contain two main elements:  interactions and transitions (which can be in turn navigations or rich behaviors). Interactions represent points where the user can interact with the application, and transitions represent a movement from one point of interaction to another. Therefore, a WebSpec diagram could be seen as a graph where interactions are the nodes of the graph and transitions represent the edges. A scenario is represented by a sequence of interactions and transitions,  e.g., <interaction1, navigation1, interaction2, rich1, interaction3> that defines a possible path of interactions between the user and the Web application.WebSpec is a visual language that has support for simulation helping customers visualize the requirement prior to its implementation. Requirement validation is done automatically by running a test suite obtained from the requirements specification, which is independent of the implementation technology used as it is based on Web browsers and not in the technology used to develop the application. As any formal language, it also provides a derivation of some parts of the application to a particular technology (GWT [18], Seaside [19],  etc.) all integrated into its supporting tool, the WebSpec  Eclipse plugin. |
---------------------------------------------

#### A26 - Capture and Evolution of Web Requirements Using WebSpec (2010)
| Data | Response |
| ---- | -------- |
| Title of Study | Capture and Evolution of Web Requirements Using WebSpec. |
| Authors | Esteban Robles Luna, Irene Garrigós, Julián Grigera, and Marco Winckler. |
| Year of publication | 2010. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | All data are presented in this study. |
| DSL Name | WebSpec. |
| Use or propose a DSL? | Use. |
| DSL Features | The plugin allows the creation of diagrams and the association of interactions with HTML mockups inside the environment. Simulations are implemented using a  small extension to the Selenium framework, and JUnit selenium tests are automatically generated from diagrams. Finally, changes are recorded and stored into XML files that could be read by different effect handlers. We have implemented effect handlers for  Seaside and GWT.  Simulate the application using WebSpec and mockups to improve communication between the different stakeholders and reduce elicitation times. Derive tests from WebSpec diagrams to reduce requirement validation times. Capture requirement changes and use them to semi/automatically upgrade the application and maintain quality standards. |
| Which DSL focus domain ? | Web Applications. |
| Technologies and Notations used in DSL development | WebSpec has been implemented as an Eclipse plugin using EMF and GMF technologies. |
| DSL type | Graphical. |
| Technique/approach/method to ensure coverage of system with test cases | This data not is presented in this study. |
| System Under Testing (SUT) data are represented in the models and how they are represented | An interaction (the counterpart of a Web page in the requirements stage) represents a point where the user can interact with the application by using its interface objects  (widgets). Interactions have a name (unique per diagram) and may have widgets such as labels, list boxes, buttons, radio buttons, check boxes and panels. Labels define the content (information) shown by an interaction. Interactions are graphically represented with a rounded rectangle which contains the interaction’s name and widgets. A  WebSpec diagram must have a starting interaction represented with dashed lines. |
| Benefits in using DSL | This requirement artifact is used to capture navigation, interaction and UI features in Web applications independently of the development process. Requirements expressed in WebSpec diagrams are easily validated due to the automatic derivation of interaction tests. Diagrams updated contributes to semi/automatically upgrade the application thus improving development times. |
| Drawbacks in using DSL | This data not is presented in this study. |
| Trends in using DSL | How WebSpec can be used in conjunction with other techniques for expressing non-interactive requirements such as accessibility and usability of Web applications. Adding RIA expressiveness to WebSpec, so that RIA features (e.g. autocomplete, hover detail, etc) can be easily specified in the diagrams. Also, the authors aim to associate WebSpec diagrams to tasks, so can monitor the progress of the development process. Insert new different alternatives to support the specification of requirements at the domain level which can be seamlessly integrated into WebSpec. |
| Others comments about study | WebSpec is a DSL (Domain Specific Language) that allows specifying navigation,  interaction and UI aspects in a more formal way than, for example, use cases. A  WebSpec diagram has two key elements: interactions and navigations. A mockup is a sketch of the “possible” application which generally represents UI  elements. Can associate interactions with mockups and WebSpec widgets with their concrete UI elements in the mockup to improve the stakeholder’s communication during the elicitation phase. There are several tools that could be used to create mockups, such as Balsamiq [1] or plain HTML. WebSpec allows using any of them as long as they provide a unique way to locate the interface elements. |
---------------------------------------------

#### A27 - TSTL: the template scripting testing language (2018)
| Data | Response |
| ---- | -------- |
| Title of Study | TSTL: the template scripting testing language. |
| Authors | Josie Holmes, Alex Groce, Jervis Pinto, Pranjal Mittal, Pooria Azimi, Kevin Kellar, and James O’Brien. |
| Year of publication | 2018. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | All data are presented. |
| DSL Name | TSTL (the template scripting testing language). |
| Use or propose a DSL? | Propose |
| DSL Features | Supports constructing SQL where clauses of arbitrary length and selecting field names based on data files. Has a random test generator that can test any SUT with a TSTL-defined harness. Provides not only automated test generation, but also continuous reporting of incremental branch coverage, delta debugging [34] for reduction of failing tests, and additional  TSTL-specific post-processing that further reduces the size and complexity of test cases for debugging. The brevity of the test generator, no matter how complex the SUT, is made possible by the common functionality of all TSTL-generated testing interfaces. The TSTL compiler produces a Python (or another target language) class that allows a test generation or manipulation tool to view a testing problem as an exploration of a (possibly infinite) graph of states. TSTL also checks arbitrary assertions/invariants defined in the language of the SUT, supporting traditional property-based testing [36,37]. TSTL  includes sophisticated support for differential testing [5,38],  where a system is tested with respect to the behavior of a reference library. TSTL makes it easy to wrap a reference system to account for expected differences and supports partial reference testing.  |
| Which DSL focus domain ? | Initial implementation [16] is, therefore, for Python and Java. |
| Technologies and Notations used in DSL development | This data not is presented. |
| DSL type | Textual. |
| Technique/approach/method to ensure coverage of system with test cases | This DSL uses SPIN for verify model described using TSTL. |
| System Under Testing (SUT) data are represented in the models and how they are represented | Directly into test scripts. |
| Benefits in using DSL | The scripting aspect indicates that TSTL is designed to be very lightweight and as easy for users to pick up as a popular scripting language. TSTL works best when the SUT language is very concise. This paper presents the latest version of the TSTL [16–18]  domain-specific language for testing, which enables a declarative style of test harness development, where the focus is on defining the actions in valid tests, not determining exactly how tests are generated. Because TSTL, inspired by the SPIN  model checker, produces a software-under-test-independent interface for testing, TSTL makes it possible for users to easily apply different test generation methods to the same system without undue effort. The same approach makes it possible for researchers to rapidly prototype novel test generation methods, and evaluate them in a context where differences in test infrastructure not relevant to the algorithms at hand can be minimized. |
| Drawbacks in using DSL | This data not is presented in this study. |
| Trends in using DSL | To port DSL to additional programming languages beyond Python and Java, and add automatic support for new properties, including information flow-based security checks. |
| Others comments about study | TSTL compiles harness definitions into an interface for testing, making generic test generation and manipulation tools for all SUTs possible. TSTL includes tools for generating, manipulating, and analyzing test cases,  including simple model checkers.  |
---------------------------------------------

#### A28 - Ubtl UML testing profile based testing language (2015)
| Data | Response |
| ---- | -------- |
| Title of Study | Ubtl UML testing profile based testing language.  |
| Authors | Johannes Iber, Nermin Kajtazovic, Andrea Holler, Tobias Rauter, and Christian Kreiner.  |
| Year of publication | 2015. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | All data are presented. |
| DSL Name | Ubtl. |
| Use or propose a DSL? | Propose. |
| DSL Features | Several commercial or open-source UML modeling tools can import/export Eclipse UML2 compatible models (Eclipse Foundation, 2014a). This makes it a viable target for Ubtl. Prominent commercial tools, which support Eclipse UML2, are for instance Enterprise Architect, MagicDraw UML, and  IBM RSM/RSA. The Ubtl Grammar, specified with the Xtext grammar, is automatically transformed to the Ubtl meta-model, parser, linker, and serializer. The Parser and Linker are responsible for reading an Ubtl file and generating an Ubtl model. Internally only the Ubtl model is used. The Serializer is responsible for transforming an  Ubtl model back to the textual representation. The Validator contains our restrictions of Ubtl. The Ubtl Generator is used to transform an Ubtl model into a UML model. It leverages the Eclipse  UML2 libraries for this task. Additionally, it uses the predefined UML models utp.profile.UML, up types.uml, and ubtl.uml. |
| Which DSL focus domain ? | Safety-critical systems. Tests using this DSL are expressed by TTCN-3, XML, and C ++. But it depends on which compiler was implemented. |
| Technologies and Notations used in DSL development | The authors developed Ubtl based on Java and Eclipse projects because of two reasons: The Eclipse UML2  project and the Xtext project. Concerning  Ubtl, is created with Xtext version based on version 2, to create a compiler. The authors developed the generator, like all other parts, with the Xtend programming language. |
| DSL type | Textual. |
| Technique/approach/method to ensure coverage of system with test cases | This data not is presented. |
| System Under Testing (SUT) data are represented in the models and how they are represented | The elements of the textual DSL are declarations and definitions. Declarations are defined by the test platform designers and may relate to types, interfaces, and classes, which a code generator can know in advance. A test engineer, on the other hand, can use these declarations to define the actual test data, runtime objects, and test cases.  The declarations, definitions, and test cases are always transformed correctly to UML according to the UML  and UTP semantics. All these elements have to be grouped in Ubtl packages, which are mapped to UML  packages. They can exist side-by-side in a package. The Ubtl contains a SUT declaration: SUTs can hold attribute and signatures. They represent the targets of test cases.  Class realizing interface  Component. When a  SUT definition becomes a property of a UML  test context, the property is tagged with the UTP  stereotype SUT. The definitions are for example Variables, Components, and Test Cases. |
| Benefits in using DSL | This textual language is automatically compiled to UML in conjunction with UTP. The benefit of using Ubtl for a code generator is that related UML and UTP models are always generated in the same way, i.e., they do not contain UML and UTP concepts a code generator cannot know beforehand, which in response simplifies the development of code generation functionality. Another advantage is that a test engineer, who is developing tests, is prevented from providing specifications that contain UML or UTP elements and features not supported by the underlying code generators. For this purpose, the authors provide a powerful Eclipse IDE for Ubtl, which automatically validates whether the code contains errors or missing properties. Further, the IDE provides content assist. For a test engineer it “feels” like any other textual programming language. Example of the use: A test engineer could specify test cases with the Ubtl IDE inside Eclipse. After the Ubtl compiler generates a UML model, a test engineer can manipulate this model with a compatible UML tool when necessary. Further, a test engineer could trigger a code generator by using the UML model. This can happen inside Eclipse or by leveraging an external tool which is compatible with the Eclipse UML2 project. The generated test cases can then be used by the target test environment. These final test cases can be written in any programming/testing language or format like  XML. In the last step, the test engineer obtains the test results of the final test platform. The benefit of this approach is that the test engineer does not have to know how the test cases have to look on the test platform. It is easy to support another test environment because just a different generator has to be developed. Another benefit is that the test cases do not have to be written for every platform over and over again. Even when there is only one target platform, Ubtl might be useful.  For instance, when the platform expects an XML  file as test input, it may be easier to specify it with Ubtl rather than using XML. Ubtl could be used by other tools. For instance, an MDD tool could specify resulting test cases or test data in Ubtl.  The advantage of this is that a tool does not have to be aware of any dedicated platform except Ubtl.  It would be easy to add other test platforms, without changing the front tools, because the corresponding generators work with the UML model.  The Ubtl compiler can be leveraged as Java library in such an automatic process. Ubtl can be used in conjunction with models of software. The test cases would be specified with Ubtl, while the resulting UML models could be transformed to test cases part of the software model or specified in the same modeling language as the model. The advantage is that it could be easier to specify test cases with Ubtl than with the target modeling language. Ubtl may be simpler and easier to understand. Ideally, the generators for the model of the software could be reused for the test cases. Ubtl can be used in conjunction with models of software. The test cases would be specified with Ubtl, while the resulting UML models could be transformed to test cases part of the software model or specified in the same modeling language as the model. The advantage is that it could be easier to specify test cases with Ubtl than with the target modeling language. Ubtl may be simpler and easier to understand. Ideally, the generators for the model of the software could be reused for the test cases. |
| Drawbacks in using DSL | Currently, only generate Eclipse UML2 models, but no corresponding diagrams. Ubtl and Acceleo generations take significantly longer when the amount of data is increased. |
| Trends in using DSL | Build a library of reusable elements, that a  system engineer can reuse to build and to customize test specifications to specific purposes, such as the integration tests using mock components for example. |
| Others comments about study | In this paper, is proposed a domain-specific language (DSL) that allows specifying tests from the UML Testing Profile (UTP). The main contribution is that only particular aspects of UTP are captured,  thereby allowing the MDD process to be narrowed to specific needs, such as supporting code generation facilities for certain types of tests or even specific statements in tests. |
---------------------------------------------

#### A29 - Using Haskell to script combinatoric testing of web services (2011)
| Data | Response |
| ---- | -------- |
| Title of Study | Using Haskell to script combinatoric testing of web services. |
| Authors | I.S.W.B. Prasetya, J. Amorim, T.E.J. Vos, A. Baars. |
| Year of publication | 2011. |
| Study objective clearly stated? | Yes. |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | All data are presented. |
| DSL Name | CTy. |
| Use or propose a DSL? | Propose |
| DSL Features | Combinatorially test web service, create Oracle tests, and define equivalence partitions. Also, can use native Haskell methods. |
| Which DSL focus domain ? | Web Services. |
| Technologies and Notations used in DSL development | This small domain specific language (DSL) embedded in the functional language Haskell. |
| DSL type | Textual. |
| Technique/approach/method to ensure coverage of system with test cases | Given a classification tree <p, the DSL can generate its full suite,  consisting of all possible test-cases it induces. We can also generate its minimalistic suite, which is the smallest suite such that every class in <p is covered at least once. |
| System Under Testing (SUT) data are represented in the models and how they are represented | Rather than providing arbitrary test-cases, in the CTM  approach, a tester first specifies how the domain of each parameter of the function above will be partitioned. The partitioning is specified with a tree structure called a classification tree. E.g. it says that the parameter age is divided into three partitions: kidl, kid2,  and adult. The last one is partitioned further into young and old. Partitions of the lowest level (which are not further partitioned) are special and are called classes. Each class logically specifies a subdomain. However, for the testing purpose, all values in this subdomain are considered equivalent. Under this assumption, we can represent a class with just one test value. This is the value we will use when the class is later used to form a test-case. We construct a class using the following notations:  "kidl" %= Int32 4. |
| Benefits in using DSL | The embedding approach gives us much expressiveness and flexibility, while the syntax is still quite clean and coverage. |
| Drawbacks in using DSL | Unfortunately,  for a function with complex input domains, its full suite is often too large (e.g. thousands in size). On the other hand, the minimalistic suite is often too small. It DSL is not graphical; it is less suitable for testers who are less proficient in programming. The testers do have to be familiar with some degree of Haskell concepts and syntax. |
| Trends in using DSL | This data not is presented. |
| Others comments about study | The Classification Tree Method (CTM) is a popular approach in functional testing as it allows the testers to systematically partition the input domain of a SUT, and specifies the combinations they want. Haskell is a very good host language for embedding DSLs. Successful examples include DSLs for writing financial contracts [3], parsers [8], and animation [5]. DSLs in Haskell get native access to its features, e.g. clean syntax, lazy evaluation, polymorphism, and higher-order functions. For us, it means that we can write powerful expressions to declaratively specify the combinations of the classes that we want to include in our test-suite, to combine test-suites, and to sort the suites. |
---------------------------------------------

#### A30 - Lightweight Model-Based Testing for Enterprise IT (2018)
| Data | Response |
| ---- | -------- |
| Title of Study |  |
| Author | @TODO |
| Year of publication | @TODO |
| Study objective clearly stated? | @TODO |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | @TODO |
| DSL Name | @TODO |
| Use or propose a DSL? | @TODO |
| DSL Features | @TODO |
| Which DSL focus domain ? | @TODO |
| Technologies and Notations used in DSL development | @TODO |
| DSL type | @TODO |
| Technique/approach/method to ensure coverage of system with test cases | @TODO |
| System Under Testing (SUT) data are represented in the models and how they are represented | @TODO |
| Benefits in using DSL | @TODO |
| Drawbacks in using DSL | @TODO |
| Trends in using DSL | @TODO |
| Others comments about study | @TODO |
---------------------------------------------

#### Article Name (YEAR)
| Data | Response |
| ---- | -------- |
| Title of Study | @TODO |
| Author | @TODO |
| Year of publication | @TODO |
| Study objective clearly stated? | @TODO |
| Are there enough data to assess the validity of the findings? If not, what are they missing? | @TODO |
| DSL Name | @TODO |
| Use or propose a DSL? | @TODO |
| DSL Features | @TODO |
| Which DSL focus domain ? | @TODO |
| Technologies and Notations used in DSL development | @TODO |
| DSL type | @TODO |
| Technique/approach/method to ensure coverage of system with test cases | @TODO |
| System Under Testing (SUT) data are represented in the models and how they are represented | @TODO |
| Benefits in using DSL | @TODO |
| Drawbacks in using DSL | @TODO |
| Trends in using DSL | @TODO |
| Others comments about study | @TODO |
---------------------------------------------
