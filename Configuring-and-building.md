
# Development environment
## Configuring local dev environment
* Install JDK 8 (it may also work on newer but wasn't tested)
* Download the newest Eclipse IDE from https://www.eclipse.org/downloads/
* Install Xtend from http://www.eclipse.org/xtend/download.html
    * Run Eclipse
    * Choose *Help -> Install New Software...* from the menu bar and Add....
    * Insert one of the update site URLs below. This site aggregates all the necessary and optional components and dependencies of Xtend.
   * Select the Xtend IDE from the category Xtend and complete the wizard by clicking the Next button until you can click Finish.
   * After a quick download and a restart of Eclipse, you can continue.
* Install EMF Validation from http://download.eclipse.org/modeling/emf/validation/updates/releases/
    * Run Eclipse
    * Choose *Help -> Install New Software...* from the menu bar and Add....
    * Insert one of the update site URLs below. This site aggregates all the necessary and optional components and dependencies of Xtend.
   * Select the EMF Validation SDK from the category EMF Validation and complete the wizard by clicking the Next button until you can click Finish.
* Install mdt-uml2 plugin from [file](https://github.com/ebIX-TT/ebix/blob/master/mdt-uml2-Update-5.0.2.zip) by choosing *Help -> Install New Software...* from the menu bar and Add.... 
* Recreate xtend and java files by running *org.ebix.umm -> src->org.xtext.umm.generateUmm.mwe2* using right-click and selcting *Run As -> MWE2 Workflow*

## Building project
### In Eclipse
* Open product configuration file org.ebix.umm.product.Umm.product
* Activate *Eclipse product export wizard*
* Select *Allow for binary cycles in target platform* option
* Choose target directory on your computer
* Click Finish button
### Maven
* Just run `mvn package` in your console. It will take a long time to build for the first time. 
### Linux build
* In order to build from Linux you have to configure *Multi platform build* by following instruction from https://wiki.eclipse.org/A_Brief_Overview_of_Building_at_Eclipse#Multi-platform_builds
* Then follow instruction from Eclipse build. The only different is that you will see new option called *Export to multiple platforms*
### Target package
* Remeber that your target application should contain JRE that can be copied from Eclipse (just put it in final directory *eclipse* directory under name *jre*). 
* Directory structure
### Debuging using eclipse
* Open in Eclipse *org/ebix/umm/META-INF/MANIFEST.MF* from org.ebix.umm project
* On tab *Overview* click *Launch as Eclipse application* in *Testing* tab
* After new Eclipse instance launches create new project *New project->Xtext->UMM project*
* Copy UML files to *UML* directory
* Build project and wait for breakpoint to activate

### Tips
* If you have many unknown compilation issues try cleaning the workspace and rebuilding it. *Project->Clean...*
* When you make small changes the safest way is to check which files were changed and copy compiled version into target binaries
* Remeber to use UTF-8 encoding especially on windows machines

## Known issues
* When run on Windows computer there will be problem with interface *org.ebix.umm.uml2text.model.CON.xtend* because it is reserved for system file. In other to deal with this issue just create file with other name (e.g. CON2) and fix dependencies. Correct file can be find in GIT. 
* mvn test won't fire test because tycho-surefire-plugin needs OSGi container. It is prefered to use *mvn verify* (it should work fine after using *mvn package*). 





