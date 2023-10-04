# Introduction

DITA is an acronym for Darwin Information Typing Architecture.

**Darwin**: Comes from the principles of specialization and inheritance from theory of evolution (Charles Robert Darwin).

**Information Typing**: All information is grouped into one of several categories.

**Architecture**: A framework that supports content development system for technical documentation.

DITA is:

* An open-standard XML-based architecture for authoring, producing, publishing, and delivering topic-based information.

* A framework for expressing and enforcing structure.

* A topic-based authoring (an aspect of structured authoring).

# History

DITA is maintained by Organization for the Advancement of Structured Information Standards (OASIS). The latest (current) version is 1.3, approved in December 2015. An errata document for DITA 1.3 was approved in June 2018.

|**Year**|**Action**|
|---|---|
|March 2001|Introduced internally at IBM|
|April 2004|OASIS formed a Technical Committee to explore and maintain DITA|
|February 2005|IBM donated DITA Open Toolkit (DITA-OT)|
|June 2005|DITA 1.0 approved as an OASIS standard|
|August 2007|DITA 1.1 approved with <bookmap> element specialization|
|December 2010|DITA 1.2 approved with structured learning for compatibility with eLearning standards|
|17 December 2015|DITA 1.3 approved with new troubleshooting topic, release management, scoped keys, and other additions requested by the user community|
|25 October 2016|DITA 1.3 Errata 01 is approved by OASIS|
|19 June 2018|DITA 1.3 Errata 02 is approved by OASIS|

[Click here](https://en.wikipedia.org/wiki/Darwin_Information_Typing_Architecture#History) for details.

# Oxygen XML Editor

Oxygen XML Editor is a multi-platform XML editor that offers advanced DITA editing support. [Click here](https://www.oxygenxml.com/) for details.

# DITA Open Toolkit (DITA-OT)

DITA Open Toolkit is an open-source publishing engine for processing and generating DITA output.

Content authored in DITA creates multiple output sources:

* PDF

* CHM

* HTML

* XHTML

# Information Architecture

Information architecture is the discipline of using structure in a meaningful way. It is used for refining and standardizing information strategy.

# Structured Authoring

Structured authoring is a standardized, methodological approach for creating content. Each piece of information is placed into tags, for example, `<tag>info</tag>`.

Each piece of content is assigned a label that is specific to the information inside the label, for example, prerequisite information is labeled as `<prerequisite>prerequisite information</prerequisite>` instead of `<p>prerequisite information</p>`.

# DITA Building Blocks

Basic building blocks of DITA are:

* [Tags](#tags)

* [Topics](#topics)

* [Maps](#maps)

![image](https://github.com/PawanKumarChauhan/TechDocs/assets/62641560/5578b791-f3f2-4100-87fb-a8bc0c2f984c)
{: .lightbox #https://github.com/PawanKumarChauhan/TechDocs/assets/62641560/5578b791-f3f2-4100-87fb-a8bc0c2f984c}

## Tags

* Also referred to as “elements”, “markup”.

* Are the smallest units of XML.

* May contain text, other tags, or both.

## Topics

* Collection of tags.

* Standalone pieces of content.

* Reused in multiple maps, or submaps.

## Maps

* Collection of topics.

* Create relationships (sequential, hierarchical, and contextual) between topics.

* Used by publishing tool (DITA-OT) for processing, publishing, and creating output.

![image](https://github.com/PawanKumarChauhan/TechDocs/assets/62641560/3c31b9fd-4977-4f79-8c6b-6375bdb280d9)

# DITA Information Types

* Are the categories of information.

* Provide the organizational framework and semantics for delivering content.

* Used for procedures, policies, and documentation.

DITA Topics are categorized into the following information types:

* [Task Topic](#task-topic)

* [Concept Topic](#concept-topic)

* [Reference Topic](#reference-topic)

![image](https://github.com/PawanKumarChauhan/TechDocs/assets/62641560/2580695f-a70a-4038-ad7c-9f54dc1bef0b)

## Task Topic

* Provides step-by-step instructions.

* Communicates prerequisite and contextual information.

Task Topic is categorized into the following types:

* [General Task Topic](#general-task-topic)

* [Strict Task Topic](#strict-task-topic)

### General Task Topic

* Provides a less-strict content model for task-oriented information.

* Facilitates the migration of legacy content that follow this model.

* Serves as the base for other document types or specializations.

* Used to create new document types or specializations.

**Structure**

`<task>`: the top-level element for the general task topic.

`<title>`: contains a heading or label for the main parts of a topic.

`<taskbody>`: the main body-level element inside a task topic.

**`<taskbody>` contains the following optional elements**:

`<titlealts>`: allows the insertion of alternate titles.

`<shortdesc>`: represents the purpose or theme of the topic.

`<abstract>`: occurs between title and body, as the initial content of a topic.

`<prolog>`: contains information (metadata) about a topic.

`<related-links>`: represent the related information links of a topic.

**Syntax**

![image](https://github.com/PawanKumarChauhan/TechDocs/assets/62641560/9220ba6a-3047-4136-b0e3-f8048017a2d8)

### Strict Task Topic

* Supports the development of instructions for the completion of a procedure.

* Built using the general task topic with the strict taskbody constraint.

**Structure**

`<task>`: the top-level element for the strict task topic.

`<title>`: contains a heading or label for the main parts of a topic.

`<taskbody>`: the main body-level element inside a task topic.

**`<taskbody>` contains the following optional elements**:

`<titlealts>`: allows the insertion of alternate titles.

`<shortdesc>`: represents the purpose or theme of the topic.

`<abstract>`: occurs between title and body, as the initial content of a topic.

`<prolog>`: contains information (metadata) about a topic.

`<related-links>`: represent the related information links of a topic.

**`<taskbody>` has a specific structure with the following elements in the same order**:

`<prereq>`: describes information the user needs to initiate the task.

`<context>`: provides background information for the task.

`<steps>`: provides a series of steps to accomplish the task.

`<steps-informal>`: provides unordered list of steps.

`<result>`: describes the expected outcome for the task.

`<example>`: provides an example that illustrates or supports the task.

`<postreq>`: describes steps the user should perform after completing the current task.

**Syntax**

![image](https://github.com/PawanKumarChauhan/TechDocs/assets/62641560/4d1f1d27-9e91-4deb-84b9-8bc16669ed0f)

## Concept Topic

* Covers “why”, “when”, and “where”.

* Provides background information, overviews, and descriptions.

### Glossary Entry

* Specialization of the **_Concept_** information type.

* Used for improving terminology information and management.

**Structure**

`<glossentry>`: the top-level element for a DITA glossary entry topic.

`<glossterm>`: represents the glossary term.

`<glossdef>`: represents the glossary definition.

`<related-links>`: optional element, represents the related information links of a topic.

**Syntax**

![image](https://github.com/PawanKumarChauhan/TechDocs/assets/62641560/1888521e-ffb5-4ba1-ac81-ce3a0d4f09ba)

#### Acronyms Defined within Glossary Entry Topic

The acronym elements of the glossentry topic include the following:

`<glossterm>`: to enter the full text to which the acronym refers.

`<glossSurfaceForm>`: to provide the appropriate rendering of the full text with the acronym.

`<glossAcronym>`: to provide the acronym text.

**Syntax**

![image](https://github.com/PawanKumarChauhan/TechDocs/assets/62641560/6a08d644-84fa-4147-86fc-7e267fe7f391)

## Reference Topic

* Provides quick look-up information/facts.

* Can be a table, but not necessary.