If your XQuery code makes use of any the builtin MarkLogic modules, such as the in-memory document update or search:search libraries, references to these modules will be flagged as errors because they are not within the source project that XQuery can see.  But there is a simple solution to this problem.

All you need to do is add the location of the MarkLogic `Modules` directory as a global library for your project.  There are a couple of ways to do this, depending on your development scenario.

1) If MarkLogic is installed on your local disk, where IntelliJ is running, it's easy.
  * Open the `File > Project Structure` dialog
  * Select `Global Libraries`, then '+'
  * On the drop-down, select `Java`
  * Navigate to and select the `Modules` directory in the MarkLogic installation.  This is `/opt/MarkLogic/Modules` on Linux
  * In the `Choose Categories of Selected Files` popup, choose `Sources`
  * In the following `Choose Modules` dialog, select any modules in your project that contain XQuery code referencing any of the MarkLogic modules. Press `OK`.
  * Any imports of builtin MarkLogic modules should no longer show as unresolved.  You can also navigate into the imported modules or functions with the usual `Find Usages` or CMD-B operations.

2) If MarkLogic is running remotely, or in a Docker container, where IntelliJ does not have direct access to the source you will need to zip them up and use that `.zip` file as the Global Library.
  * Login to the system where MarkLogic is installed
  * Navigate to the `Modules` directory (ie, `/opt/MarkLogic/Modules`)
  * Run this command: `zip -r /some/path/marklogic-modules.xqy MarkLogic`, or the equivalent on your system.
  * Move the zip file to a convenient location on your local machine.  This can be shared by multiple projects.
  * Perform the steps above, but instead select the zip file as the library

That's it.  Do keep in mind that it you're using a zip file, or a copy of the `Modules` directory, that when you update MarkLogic the library code you see will be out of date.  Just refresh the zip file from the latest MarkLogic installation.  You will probably need to close and re-open the IntelliJ project to see the updates.