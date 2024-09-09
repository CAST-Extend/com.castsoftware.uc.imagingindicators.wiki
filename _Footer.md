Welcome to the com.castsoftware.uc.imagingindicators wiki!

**Warning:** The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License.
Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license.

# **Table of content**

* [Introduction](#introduction)
* [In what situation should you install this extension?](#In-what-situation-should-you-install-this-extension)
* [AIP Console compatibility](#AIP-Console-compatibility)
* [Supported DBMS servers](#Supported-DBMS-servers)
* [Configuration instructions](#Download-installation-and-configuration-instructions)
* [Operation instructions](#Operation-instructions)
* [Analysis processing](#Analysis-processing)
* [Checks to be performed upon analysis](#Checks-to-be-performed-upon-analysis)
* [What results can you expect?](#What-results-can-you-expect)
* [Known issues](#Known-issues)
* [Limitations and potential enhancements](#Limitations-and-potential-enhancements)
* [Release Notes](#Release-Notes)

## Introduction
In order to ensure the quality of the data produced by CAST Analysis, we are collecting a set of indicators that can help determine if the data is suitable for use with the Imaging product.
These indicators may include metrics such as the accuracy and consistency of the data, as well as the completeness and reliability of the source code.
By collecting and analyzing these indicators, we can better assess the quality of the data and make informed decisions about whether it is appropriate to use with the Imaging product.
This will ultimately help to ensure that our customers receive the best possible results from our software.

## In what situation should you install this extension?
Use this extension to collect a set of indicators for a specific application which can later be used for various data analysis.

## AIP Console compatibility
This extension has been tested with AIP Console 1.28.x, 2.x and above, and AIP 8.3.39 and above.

## Supported DBMS servers
<html>
<body>
<!--StartFragment-->

CAST AIP release | CSS Any release | Oracle | Microsoft
-- | -- | -- | --
All supported releases |  Supported | Not Supported | Not Supported

<!--EndFragment-->
</body>
</html>

## Download, installation and configuration instructions
Follow the instructions available at https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP to download and install the extension. No configuration is required. The analysis automatically executes the extension.

## Operation instructions
This extension requires an active dashboard service to be configured with the AIP Console. 

## Analysis processing
The analysis automatically executes the extension during the end analysis state and after the snapshot generation.

## Checks to be performed upon analysis
This extension executes few queries and saves the data in a database table in Knowledge Base (_local schema)
1. Check if table is created with the name img_indicators
2. Check if date is been populated in this table.
Note: As this extension runs and populates data per analysis, so one will be able to see multiple rows in img_indicators table

## What results can you expect?
This extension executes queries against the three schemas used to analyze an application i.e. _mngt, _local and _central schemas. 
It delivers the results in a table which it creates in knowledge base (_local schema) during end analysis state and populates this table with the data during snapshot state.
The report provides the following check information:
<html>
<body>
<!--StartFragment-->

Sr. No. | Item | Type | Why
-- | -- | -- | --
1 | Number of runs/scans to make analysis compliant with IMAGING | Data Collection | This Data will help in figuring out how many Iterations of Analyis/Snapshot happened to make the scan Imaging Compatible. There may be various reasons to  do these iterations, some are listed below:1. Missing source code received from customer2. Issue in analysis and after applying a workaround or fix, another iteration of analysis or snapshot required.3. All the required files are not analyzed and some configurations or enhancements made to cover those files.4. Validations done for missing transactions, added/removed entry/end points.
2 | App Size (KLOC) | Validation | Validation check to figure out the variation in lines of code per iteration, due to adding missing code, addressing unanalyzed code or removing test/generated/3rd party code from analysis. This will help in getting the information about overall application journey in terms of LOC and also help to identify that in which particular tech stack its happening more frequently.
3 | Artefact coverage ratio | Indicator | This indicator gives the percentage of Artifacts('Progress Program','Cobol Program','C++ Class','VB.NET Class','ColdFusion Fuse Action','VB MDI Form','SHELL Program','ColdFusion Template','C/C++ File','C# Class','Java Class','VB Module','Session') involved in transactions. Ideally more than 50% of the artefacts should have to be covered by various transactions.It will help investigate:1. If certain artefacts are not part of transactions2. Identify the root cause3. Do customization if required to cover missing artefacts or provide valid justification
4 | Number of complex transaction having more than xxxxxxx (5000) number of objects | Validation | This validation check help in finding the very complex transactions having more that certain number of objects. This will help:1. In finding the most complex transactions2. If there is any action required here like reducing the complexity of these transactions.3. Communicating upfront about complex transactions that it will require more time to load in imaging or to load these kind of transactions we need a change in infrastructure like increasing RAM or HD space etc.
5 | Data entities used by transactions | Indicator | This indicator will help in finding how many Data Entities(mainly SQL Tables) are been covered by various transactions. Ideally 90% or more data entities should have to be covered by transactions. This will help:1. Finding out the unused entities2. If these are really unused or links are not formed due to some misconfiguration or limitation
6 | Ratio of complete transaction x LoC | Indicator | This indicator helps us in finding out the LOCs covered per transaction.Empirically, on FP measure we noticed that for jee/.net application, we see about 1 complete transaction per Kloc (without SQL), with a variation of +/-20%This might be applicable, with only the 20% acceptance, as per for FP several transaction are excluded at the end, so we could accept more valid transaction.Formula : #non-empty-transaction / #Kloc(jee/.net)This indicator will help us:1. How much LOC is been covered by total number of transactions.2. If the LOC covered by transactions is less (+-20%) as compared to total LOC, one should have to check the transactions and try to find out if more valid transactions should be there.
7 | Ratio of non-empty transaction | Indicator | This indicator helps us in finding out the percentage of empty transactions. Ideally 80% or more transactions should have to be covered. If its not the case then one need to identify if more entry/end points needed, or some configurations need to be updated or something is not supported out of the box so requirement of advanced configuration. This indicator help:1. In finding and fixing the non empty transactions.
8 | Class coverage ratio | Indicator | This indicator helps in finding out percentage of Program/Classess involved in varoius valid transactions. Ideally it should be 50% or more. This will help:1. In finding the the uncovered programs/classes2. Root cause of it to be investigated and ratio should have to increased
9 | Program/Classes in Transaction | Indicator |  
10 | Number of links | Validation | This validation check will help us to get an idea about the amount of valid links. Behind this data, we need to understand what would be the variation in number of links, then percent of evolution of links that lead to poor IMAGING to good IMAGING implementation.Amount of link that are validated (dynamic links that have been deactivated should not be part of amount of links)
11 | Ratio of Message Queues not connected | Indicator | A message queue is a form of asynchronous service-to-service communication used in serverless and microservices architectures. Messages are stored on the queue until they are processed and deleted. Each message is processed only once, by a single consumer. Message queues can be used to decouple heavyweight processing, to buffer or batch work, and to smooth spiky workloads.This indicator will help us to identify how many Message Queues are involved in transactions. This will help to identify:1. If message queues are disconnected2. Figuring out the root cause and identify if some configuration is missed or its not supported or candidate of some advanced configuration
12 | Ratio of SOAP Java Operation not connected | Indicator | SOAP is the Simple Object Access Protocol, a messaging standard defined by the World Wide Web Consortium and its member editors. SOAP uses an XML data format to declare its request and response messages, relying on XML Schema and other technologies to enforce the structure of its payloads.This indicator will help in finding out ratio of SOAP operation not part of transactions.1. If SOAP Operations are disconnected2. Figuring out the root cause and identify if some configuration is missed or its not supported or candidate of some advanced configuration
13 | Ratio REST calls not connected | Indicator | REST requires that a client make a request to the server in order to retrieve or modify data on the server. A request generally consists of: an HTTP verb, which defines what kind of operation to perform. a header, which allows the client to pass along information about the request.This indicator will help in finding out ratio of REST calls not part of transactions.1. If REST Calls are disconnected2. Figuring out the root cause and identify if some configuration is missed or its not supported or candidate of some advanced configuration
14 | Ratio of operation calls not connected | Indicator | JAX-RS is a JAVA based programming language API and specification to provide support for created RESTful Web Services. Its 2.0 version was released on the 24th May 2013. JAX-RS uses annotations available from Java SE 5 to simplify the development of JAVA based web services creation and deployment.This indicator will help in finding out ratio of JAX RS Operation Calls not part of transactions.1. If JAX RS Operation Calls are disconnected2. Figuring out the root cause and identify if some configuration is missed or its not supported or candidate of some advanced configuration
15 | Number of unreviewed dynamic links | Validation | This validation check will help us to identify how many DLMs are not been reviewed. Ideally 100% of the DLMs should have to be reviewed.This check will help us:1. To find out the possibility of false links if DLMs are unreviewed
16 | Ratio of Spring MVC not connected | Indicator | Spring MVC is a Java framework that is used to develop web applications. It is built on a Model-View-Controller (MVC) pattern and possesses all the basic features of a spring framework, such as Dependency Injection, Inversion of Control.This indicator will help in finding out ratio of SPRING MVC Operation Calls not part of transactions.1. If Spring MVC Operation Calls are disconnected2. Figuring out the root cause and identify if some configuration is missed or its not supported or candidate of some advanced configuration
17 | Ratio of TypeScript/angular/Node operation calls not connected | Indicator | TypeScript is a popular choice for programmers accustomed to other languages with static typing, such as C# and Java. TypeScript's type system offers many of the same benefits, such as better code completion, earlier detection of errors, and clearer communication between parts of your program.This indicator will help in finding out ratio of Typescript/angular/react/node Calls not part of transactions.1. If Spring Typescript/angular/react/node Calls are disconnected2. Figuring out the root cause and identify if some configuration is missed or its not supported or candidate of some advanced configuration
18 | AEFP/AETP | Indicator |  
19 | Logs Information missing files/dlls/jars | Validation | This validation check will help us in finding the number of missing files/projects/dependencies(jar, dlls) present in the provided source code for analysis. This will help us:1. In finding out the impact of missing code as it will surely impact links and hence Imaging results
20 | TFP/DFP ratio | Indicator | This check will help us in identifying  if there are artifacts with high Data Element Types (DET) / Record Element Types (RET) values. If there are then check the objects with issues and remediate them. If the issue still exists, raise a support ticket
21 | Number of Valid entry points | Indicator | This check will help in identifying the number of entry points added/deleted/updated during the analysis journey
22 | Number of Valid end points | Indicator | This check will help in identifying the number of end points added/deleted/updated during the analysis journey
23 | Number of Exclusions made in TCC | Indicator | This check will help in identifying the number of exclusions made during the analysis journey
24 | Unanalyzed Code | Validation | This check will help in identifying the unanalyzed code found and handled during the analysis journey
25 | Missing Tables | Validation | This check will help in identifying the missing tables in the delivered source code
26 | Number of tickets to make analysis compliant with IMAGING | Data Collection | This check will help in identifying the number of support tickets opened for various issues found during analysis to make the analysis Imaging compliant.
27 | Technology | Data Collection | This check will help in identifying the candidate technologies in the provided source code.
28 | Extensions Installed | Data Collection | This check will help in identifying number of extensions used to make the analysis compatible with Imaging
29 | Use Case | Data Collection | This check will help in identifying the Use Case associated with the current scan.
30 | Technical Code Review | Validation | This check will help in identifying the percentage of Technical Code (not part of any functionality) in the provided source code.

<!--EndFragment-->
</body>
</html>

## Known issues
None

## Limitations and potential enhancements
None

## Release Notes
### Version 1.0.1
- Initial publication

### Version 1.0.2
1. **Application Name**: Extension was not capturing the app name, which is fixed.
1. **Artifact Coverage Query**: The query was not applied correctly; it was returning count. Fixed the same now its returning % value. Changed the datatype of this column to Varchar.
1. **No of Complete transactions**: Changed the column name to No of complex transactions and changed the query, as applied one was not correct.
1. **Ratio of non-empty transactions**: The query was returning ratio of empty transaction; Correction has been made to get the ration of non-empty transactions.
1. **Extension Installed:** Added version number in the extensions applied.
1. **Technical Code review**: The query applied was wrong, corrected the same.
1. **Program in Transaction**: Deleted the column as the query applied was same as Class Coverage ratio.
1. **Batch file**: A batch file has been added to run the extension offline.
1. **Excel Output**: Added capability to generate an excel file having Imaging Indicator Data.

### Version 1.0.3
1. **Ratio of non-empty transactions**: The query was returning ratio of empty transaction as None. Because of this extension was failing to generate the CSV file through Batch mode execution; This has been fixed.
1. **TFP DFP Ratio**: The value for this entry was inserting as NULL, which is fixed.
1. **Artifact Coverage Ratio**: Duplicate % being added for the value of "artifact coverage ratio", This has been fixed.
1. **AEFP AETP Ratio**: Query was running on local schema instead of central schema, This has been fixed.

### Version 1.0.4
1. All the data will be inserted into img_indicators_central table of central VM - tooling3 when we are running this extension through AIP console as well as batch tool(In batch tool central VM details are parametrized).



