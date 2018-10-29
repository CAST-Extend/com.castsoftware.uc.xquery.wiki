>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [XQuery versions compatibility](#compatibility)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
   - [List of quality rules - per technical criteria](#rulespertc)
- [Known issues](#knownissues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#releasenotes)

<a name="introduction"></a>
# Introduction 
This extension adds support, especially quality checks and AEP computation, for **XQuery** (XML Query).    
Impact analysis is not supported.     

<a name="situation"></a>
# In what situation should you install this extension?
When your JEE or .NET application makes usage of XQuery **and** .xq, xql, .xqm, .xqy or .xquery files are delivered along with Java or .NET source code. This extension will **analyze these XQuery source files** and perform couple of quality checks, and allow AEP computation for you Java / XQuery application.    

On the other hand, if your Java application uses XQuery API for Java (XQJ) (or similar for .NET), and no external XQuery source files are delivered, then this extension should not be used. Another type of extension would be needed, in order to extract the XQuery statements from the Java code, and apply quality rules to the latter.
Also, XQJ is used in the context of XML databases, so Transaction identification would be a must in this latter case, whereas the current extension mostly targets **XML transformation** (XML to XML, or XML to HTML) which usually does not involve link participating to a transaction.

<a name="compatibility"></a>
# XQuery versions compatibility

This extension is compatible with following versions of XQuery :

| XQuery version   | Supported | Comment |
| -----------------|:---------:|:--------|
| XQuery 1.0          |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| XQuery 3.0          |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| XQuery 3.1          |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.2.12, and will be also in future versions.
It relies on Universal Analyzer and Extension SDK.

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 

<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of a Universal analysis.
Since it does not bring its own discoverer, AIA need to **add manually a new Analysis Unit**, for Universal Analyzer, and select XQuery language as well as root of source files.

![Manual AU configuration](https://github.com/CAST-Extend/com.castsoftware.uc.xquery/blob/master/UA%20XQuery%20AU%20manual%20creation%20in%20CMS.png)

* Edit Dashboard Service
* Import Assessment Model

If installed on a fresh triplet, a unique **Import Assessment Model** is sufficient (AIP 8.2.x).        
For AIP 8.3.x, this is no more required.

<a name="operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
none.        
XQuery files will be analyzed where there live.

<a name="analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
* The UA engine will run on the selected source code, and save XQuery objects in the Analysis Service.
  * This task produces a log file, accessible from CMS GUI, and important to check.            
* At snapshot time, the framework will compute XQuery quality rules for these object types.       
  * This task writes records in mytriplet_local.dss_history table, important to check in case of issue.       

<a name="checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Errors should be fixed.
  * Warning messages should be explained or fixed        
Following Warning message is harmless (and expected): you should ignore them         
> Warning	MODULMSG ; Job execution	An unnamed object of type 'XXXXX' has been detected         

Following Warning messages is harmful in some case: you should investigate them 
> Warning	MODULMSG ; Job execution	Extension com.castsoftware.uc.xquery has encountered an issue : 
Internal problem.

Following Warning messages are harmful in some case: you should investigate them         
> Warning	MODULMSG ; Job execution	end of string ''' not found        
> Warning	MODULMSG ; Job execution	File skipped : D:\CASTMS\Deploy_826\TC10\XQ\foo.xq

* Check Analysis Unit content
  * Check at least that the number of XQuery Module is equal with the DMT package content (number of .xq files)
  * Check that you have a decent number of XQuery Function if you have Library Modules or Main Modules declaring XQuery Functions.
In case of mismatch, there is likely a parsing error.
    
Sample AU content:

![Sample AU content with the 2 object types](https://github.com/CAST-Extend/com.castsoftware.uc.xquery/blob/master/XQuery%20AU%20content.png)

<a name="expect"></a>
# What results can you expect?

Custom objects will be created in Analysis Service as follow:

<a name="objects"></a>
## List of custom objects
| ID          | icon     | Custom object type    | 
| ------------|:--------:|:----------------------|
| 2106007     |<img src="https://github.com/CAST-Extend/com.castsoftware.uc.xquery/blob/master/XQuery_Module.ICO" alt="Module" width="32" height="32"> |XQuery Module         |
| 2106008     | <img src="https://github.com/CAST-Extend/com.castsoftware.uc.xquery/blob/master/XQuery_Function.ICO" alt="Function" width="32" height="32">  |XQuery Function       |

<a name="links"></a>
## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| calllink        | XQuery Function |  XQuery Function |  (Not yet available)                                           |

<a name="graphical"></a>
## Sample graphical view in Enlighten

![Sample Graphical View](https://github.com/CAST-Extend/com.castsoftware.uc.xquery/blob/master/EN_GV_XQuery%23001.png)

New quality rules will be visible in CAST Dashboards.

<a name="rules"></a>
## List of quality rules
| ID          | Quality Rule name                                                                                       | 
| ------------|:--------------------------------------------------------------------------------------------------------|
| 2106000     | XQuery: StrongTypingInModuleVariableCheck                                                               |
| 2106002     | XQuery: StrongTypingInFunctionDeclarationCheck                                                          |
| 2106004     | XQuery: XQueryVersionCheck                                                                              |

They are contributing to 2 different Technical Criteria as follow:

<a name="rulespertc"></a>
## List of quality rules - per technical criteria

| 61009       | Complexity - Algorithmic and Control Structure Complexity                                     | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2106000     | XQuery: StrongTypingInModuleVariableCheck                                                     |
| 2106002     | XQuery: StrongTypingInFunctionDeclarationCheck                                                |


| 61004       | Architecture - OS and Platform Independence                                                   | 
| ------------|:----------------------------------------------------------------------------------------------|
| 2106004     | XQuery: XQueryVersionCheck                                                                    |


<a name="knownissues"></a>
# Known issues

- invalid bookmark for QR XQuery: XQueryVersionCheck, in Dashboard violation viewer. Only first character is highlighted in red. This occur when the violation is due to missing version declaration. Invalid version have a correct bookmark.

<a name="limitations"></a>
# Limitations and potential enhancements

- Better differentiation between info and debug log messages.
- Add symbol resolution (manage imports)
- Create callLink, from XQuery Function to XQuery Function. 
- Create includeLink (for Import statement)...
- Create links from Java & .NET to XQuery Module when used by Java /.Net code.
- Identify third party XQuery libraries and set them external to the application (or provide a config file for that, so the AIA can exclude them at will)
- Add more quality rules from existing best practices and open source tools
- Add CWE rules related to XQuery injection / XPath injection (CWE-91)
- Compute metric.BodyCommentLinesCount for XQueryModule objects. This will make MI3 and MI4 look different (SEI Maintainability Index 3 and 4).    
- Compute LoC and comment LoC metrics for XQueryFunction objects.    

<a name="releasenotes"></a>
# Extension versions Release Notes

## Version 1.0.4
Initial public version. Package initialization. Not for use.

## Version 1.2.0
More tests and more fixes.    

## Version 1.2.1
Important fix : List of XQuery file extensions dynamically fetched thanks to get_ua_options() API    

## Version 2.0.0
Support of AEP computation:
Following properties are computed and set for XQuery_Module objects:    
* checksum.CodeOnlyChecksum
* metric.CodeLinesCount
* CAST_MetricAssistant_Metric_cyclomaticComplexity.cyclomatic (Cyclomatic Complexity)
* CAST_MetricAssistant_Metric_rawSQLComplexity.rawSQLComplexity (Raw SQL Complexity)    

Following distributions are computed and set for XQuery_Module objects:    
* Size Distribution   (<metric id="65105")
* Coupling Distribution (<metric id="65350")
* Cyclomatic Complexity Distribution (<metric id="65501")

Correct bookmark for XQueryModule. As a result, previous known issue has been cleared. As a result, source code is now correctly displayed in source code viewer (F11 in Enlighten).

## Version 2.0.1
* Added COST_CONFIG data package (.pck) for XQuery technology.    

## Version 2.0.2
* Clean the code and enhance the logging.    

## Version 2.0.3
* Fixed an issue reported as an Internal Error on some source files (line 120):     
`UnboundLocalError: local variable 'param' referenced before assignment   `     
As a consequence, with the new version, the number of violations StrongTypingInFunctionDeclarationCheck will increase (Warnings of 2.0.2 are transformed in violations).     

## Version 2.1.0
* Exclusions for QR StrongTypingInModuleVariableCheck: variables with following name should not be reported as violations:    
  * $automator    
  * $context    
  * $Ordercontext    
  * $outboundMessage    
  * $log    
  