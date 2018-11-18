# Main information
The aim of this project is to generate tool (TTool) for UML-2-XSD transformation for [Ebix](https://www.ebix.org). The tool is based on Eclipse platform. 
It is created using [Xtend](https://en.wikipedia.org/wiki/Xtend) and [Xtext](https://en.wikipedia.org/wiki/Xtext) technologies. 
UMM - custom language defined for this tool

## Workflow
UML-2-XSD transformation is performed in following steps:
* _UML -> text(umm)_- information from UML file are transformed to text files in UMM format
* _text(umm) -> ODS_ - writing UMM files as a single spredsheet; for easier debuging
* _text(umm) -> xsd_ - writing UMM files in final XSD format

# Project structure
The most important projects are: [org.ebix.umm](https://github.com/ebIX-TT/ebix/wiki/_new#orgebixumm) and [org.ebix.umm.uml2text](https://github.com/ebIX-TT/ebix/wiki/_new#orgebixummuml2text)
## org.ebix.umm
The main project that holds  most logic of this tool.

## org.ebix.umm.platform
Empty project needed for product generation
## org.ebix.umm.product
Projects that defines platform for the final runtime. 
## org.ebix.umm.sdk
Empty project needed for product generation
## org.ebix.umm.test
Project with tests.
* BaseTestCase - generic test case
* UML2TxtParserTest - test checking that uml file can be transformed into spreadsheet (ods) file. 
* UMMGeneratorTest - currently unused
## org.ebix.umm.ui
Definition of Eclipse Platform features such as: dialogs, editor assistance etc. It is needed for proper UMM files hanlidng. 
## org.ebix.umm.uml2text
Project in which uml-2-text is defined. Everything is defined 
