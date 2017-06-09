This is an open source project.  If you would like to get involved with the development of this code, please contact
[Ron Hitchens (ron@overstory.co.uk)](mailto:ron@overstory.co.uk).

To build and run the code locally, do the following:

* Clone the [GitHub repository](https://github.com/overstory/marklogic-intellij-plugin) to your machine
* At the top of that source tree, run: ```./gradlew clean dist idea``` (on Windows, use ```gradlew.bat``` with the same args)
  * **NB**: Do not directly import the Gradle ```build.gradle``` file into IntelliJ.  It will not create the right kind of project to build and test IntelliJ plugins.  There are rules in the ```idea.gradle``` file that tweak the generated IntelliJ project.
* Run IntelliJ (2017.1 or later, as of this writing)
* Open the ```marklogic-intellij-plugin.ipr``` file at the top of the source tree.
* When the project has opened up and finished indexing:
* Select File > Project Structure...
* In the window that pops up, click on Project in the left column
* Under Project SDK, the drop-down will probably say ```No SDK```
* Click ```New...``` and select ```IntelliJ Platform Plugin SDK``` from the dropdown
* Navigate to where IntelliJ is installed and select it as an SDK (On Mac, this will the be ```Contents``` directory inside the ```.app``` directory.  On other OSs, it will be the directory containing ```lib```)
  * If you want IntelliJ SDK sources in scope, you can run the Gradle tasks ```downloadSdk``` and ```unzipSdk``` (after updating the current version number at the top of ```build.gradle```) to use the Community Edition SDK source.  This generally isn't necessary. 
* IntelliJ will probably prompt for an SDK language version, select ```1.8```, which should be the default.
* To compile and run the code in a plugin sandbox, create a new Run Configuration by selecting Edit Configurations, clicking the plus sign, then selecting Plugin as the type
* Give the new run config a name, such as Run Plugin
* Clicking the green Run triangle should cause a new instance of IntelliJ to be launched which will have the current state of the plugin installed in it.
* Edit/Run/repeat as needed.

**Note**: To build a bundled zip file containing the plugin, which can be installed into an instance of IntelliJ, you need to build it with Gradle.  Selecting the Build > Prepare Plugin Module ... menu item will ***not*** build a valid plugin bundle.  The one it produces will be missing some important dependencies.

To build a plugin bundle, on the command line run ```./gradlew dist```.  This will produce a zip file in the subdirectory ```build/distributions/marklogic-intellij-plugin.zip```.  This is the file that can be loaded into IntelliJ by using the Preferences > Plugins > Install Plugin From Disk dialog.

If you want to make independent changes to the code and submit them to this project, you can create a Pull Request on GitHub.  We strongly urge you to contact us before undertaking any significant work.

June 2017, [Ron Hitchens (ron@overstory.co.uk)](mailto:ron@overstory.co.uk)
