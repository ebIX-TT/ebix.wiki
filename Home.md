# Development environment
## Configuring local dev environment
* Install JDK 8 (it may also work on newer but wasn't tested)
* Download the newest Eclipse IDE from https://www.eclipse.org/downloads/
* Install Xtend from http://www.eclipse.org/xtend/download.html
    * Run Eclipse
    * Choose *Help -> Install New Software...* from the menu bar and Add....
    * Insert one of the update site URLs below. This site aggregates all the necessary and optional components and dependencies of Xtend.
   * Select the Xtend IDE from the category Xtend and complete the wizard by clicking the Next button until you can click Finish.
   * After a quick download and a restart of Eclipse, Xtend is ready to use.
## Building project
### In Eclipse
* Open product configuration file org.ebix.umm.product.Umm.product
* Activate *Eclipse product export wizard*
* Select *Allow for binary cycles in target platform* option
* Choose target directory on your computer
* Clock Finish button
### Maven
* Just run `mvn package` in your console
### Linux build
* In order to build from Linux you have to configure *Multi platform build* by following instruction from https://wiki.eclipse.org/A_Brief_Overview_of_Building_at_Eclipse#Multi-platform_builds
* Then follow instruction from Eclipse build. The only different is that you will see new option called *Export to multiple platforms*
### Target package
* Remeber that your target application should contain JRE that can be copied from Eclipse (just put it in final directory *eclipse* directory under name *jre*). 
* Directory structure
    
### Tips
* When you make small changes the safest way is to check which files were changed and copy compiled version into target binaries




