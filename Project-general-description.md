# Main information
The aim of this project is to generate tool (TTool) for UML-2-XSD transformation for [Ebix](https://www.ebix.org). The tool is based on Eclipse platform. 
It is created using [Xtend](https://en.wikipedia.org/wiki/Xtend) and [Xtext](https://en.wikipedia.org/wiki/Xtext) technologies. 
UMM - custom language defined for this tool

## Workflow
UML-2-XSD transformation is performed in following steps:
* _UML -> text(umm)_- information from UML file are transformed to text files in UMM format
* _text(umm) -> ODS_ - writing UMM files as a single spredsheet in ods format; for easier debuging
* _text(umm) -> xsd_ - writing UMM files in final XSD format
## Directory structure of UMM Project (within TTool)
* _uml_ - directory in which source UML file from DrawMagic should be put
* _backup-uml_ - backup directory for UML files. On each run subdirectory with date and time is created
* _model-text_ - directory contaning intermediary umm files as well as ods
* _schemas_ - final xsd files

# Project structure
The most important projects are: [org.ebix.umm](https://github.com/ebIX-TT/ebix/wiki/_new#orgebixumm) and [org.ebix.umm.uml2text](https://github.com/ebIX-TT/ebix/wiki/_new#orgebixummuml2text)
## org.ebix.umm.documentation
Some basic information about this project. Not all information are up-to-date. 
## org.ebix.umm
One of two main projects of this too. It holds both umm specification and xsd generation. 
### The most important classes
* _org.ebix.umm.GenerateUmm.mwe2_ - umm language generator. More information about mechanism can be find here [Xtext MWE2](https://www.eclipse.org/Xtext/documentation/302_configuration.html). 
* _org.ebix.umm.Umm.xtext_ - umm language definition. If you change definition remeber to re-run generator so this information propagate to other projects. 
* _org.ebix.umm.Umm.generator.GenerateXsd_ - start of xsd generation. In other to be compliant with XSD standard and Ebix requiments some magic tricks (like replace) are done here. 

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
Project in which uml-2-text transformation is defined.

### The most important classes
* _org.ebix.umm.uml2text.builder.UmmBuilder_ - wrapper for uml-2-umm transformation. **Start from this class.**
* _org.ebix.umm.uml2text.Uml2Text_ - some uml preprocessing and proper umm generation (*processFile()* method). 
* _org.ebix.umm.uml2text.<XXX>2Text_ - this classes define how different uml construct should be transformed to umm. 
* _org.ebix.umm.uml2text.ods.Uml2Ods_ - writing uml as a ods file

You can run test uml-2-umm from _org.ebix.umm.uml2text.Uml2Text.main()_

## Developers tips
* In order to fix information in xsd you should change files in org.ebix.umm project. You should start with GenerateXsd.xtend class and then analyze whether changes should be in this file. 
* In order to add new UML constraints or attributes remeber to add it in umm file, in Uml2Text class and GenerateXSD.xtend
* Don't be affraid to use debuger or at lease putting debug information to standard output
* Remember to ignore generated files in your git repository configuration so you can follow what are the real changes. Otherwise you will be floded with false changes. 
