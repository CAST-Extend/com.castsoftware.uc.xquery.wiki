# Introduction
This extension adds support, especially quality checks, for **XQuery** (XML Query).

# In what situation should you install this extension?X source files.
When your JEE application makes usage of XQuery and .xq, xql, .xqm, .xqy or .xquery files are delivered along with Java source code. This extension will analyze these XQuery source files.

# XQuery versions compatibility

This extension is compatible with following versions of XQuery :

| XQuery version   | Supported | Comment |
| -----------------|:---------:|:--------|
| XQuery 1.0          |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| XQuery 2.0          |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |   |
| XQuery 3.0          |   ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)  | Not tested : XSLT 3.0: became a W3C Recommendation on 8 June 2017  |


# CAST AIP compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.2.6, and will be also in future versions.
It relies on Universal Analyzer and Metric Assistant v2 (MAv2).

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 

# Configuration instructions

Once registered, this extension is integrated to the normal process of a Universal analysis.

* Edit Dashboard Service
* Import Assessment Model

If installed on a fresh triplet, a unique **Import Assessment Model** is sufficient (AIP 8.2.x).        
For AIP 8.3.x, this is no more required.

# Operation instructions

## Source preparation and analysis configuration instructions
none. XQuery files will be analyzed where there live.


## Analysis processing

Analysis will be conducted as follow:       
* The UA engine will run on the selected source code, and save XQuery objects in the Analysis Service.
  * This task produces a log file, important to check.            
* At snapshot time, the framework will computed XQuery quality rules for these object types.       
  * This task writes records in mytriplet_local.dss_history table, important to check in case of issue.       

## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Error should be fixed.
  * Warning messages should be explained or fixed        
Following Warning is harmless (and expected): you should ignore them         
> Warning	MODULMSG ; Job execution	An unnamed object of type 'XXXXX' has been detected         

* Check Analysis Unit content
  * Check at least that the number of XQuery Files is equal with the DMT package content (number of .xq files)
  * Check that you have a decent number of XXXX 
In case of mismatch, there is likely a parsing error.
- Check that the source code in Deploy folder **has been preprocessed**.
- Use **UA Assistant** tool, Preview feature to test interactively a few source files (preprocessed ones).
- Adapt the LanguagePattern.xml's regexp if needed.
    
Sample AU content:
TOBE


# What results can you expect?

Custom objects will be created in Analysis Service as follow:

## List of custom objects
| ID          | Custom object type    | 
| ------------|:----------------------|
| 12000009    | XQuery File           |
| 12000006    | bla                   |
| 12000007    | bla                   |

## List of links between custom objects
| link type       | Caller type  | Callee type   | Comment                                                          | 
| ----------------|:-------------|:------------- |:-----------------------------------------------------------------|
| accessLink      | XML file     |  XSL file     |  Handled by UA MM                                                |
| calllink        | XSL Template |  XSL Template |  Handled by UA MM                                                |

## Sample graphical view in Enlighten
TOBE

New quality rules will be visible in CAST Dashboards.

## List of quality rules
| ID          | Quality Rule name                                                                                       | 
| ------------|:--------------------------------------------------------------------------------------------------------|
| 12700010    | Avoid using the operator // near the root (XQuery)                                                      |
| 12700014    | Avoid using empty content for instructions like xsl:for-each, xsl:if, xsl:when and xsl:otherwise (XSLT) |
| 12700008    | Set the indent attribute in the output declaration to off when outputting XML or HTML (XSLT)            |
| 12700004    | Avoid use of very long xpath queries (XQuery)                                                           |
| 12700012    | Avoid using the operator // in XPath expressions (XQuery)                                               |

They are contributing to 3 different Technical Criteria as follow:

## List of quality rules - per technical criteria
| 61009       | Complexity - Algorithmic and Control Structure Complexity                                     | 
| ------------|:----------------------------------------------------------------------------------------------|
| 12700012    | Avoid using the operator // in XPath expressions (XQuery)                                       |

| 61024       | Programming Practices - Structuredness                                                        | 
| ------------|:----------------------------------------------------------------------------------------------|
| 12700004    | Avoid use of very long XPath queries (XQuery)                                                 |
| 12700008    | Set the indent attribute in the output declaration to off when outputting XML or HTML (XSLT)  |

| 61031       | Complexity - Empty Code                                                                    | 
| ------------|:-------------------------------------------------------------------------------------------|
| 12700014    | Avoid using empty content for instructions like xsl:if, xsl:when and xsl:otherwise (XSLT)  |


# Known issues

- Missing icons for all 3 objects types


# Limitations and potential enhancements

- Add links from Java to XQuery.
- Add CWE rules related to XQuery injection.
