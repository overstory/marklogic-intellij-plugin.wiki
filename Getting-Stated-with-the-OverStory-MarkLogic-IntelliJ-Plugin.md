## To get started using this plugin to do MarkLogic debugging, do the following

* Install the plugin in IntelliJ
  * Go to Preferences > Plugins
  * Scroll down and look for "XQuery Support + MarkLogic Debugging" in the list of plugins.  If it's there, it's already supported.  If a newer version is available it will offer a button to update to the latest version.
  * If not there, click Browse Repositories...
  * Search for "MarkLogic" to find the "XQuery Support + MarkLogic Debugging" plugin in the Languages group
  * Click Install and then Restart IntelliJ to get the plugin loaded
  * If you're given a pre-release .zip file, Choose Install Plugin From Disk and select that file
* Setup A Run Configuration
  * Bring up the Run Configurations dialog (MainMenu > Run > Edit Configurations..., or the dropdown on the Run toolbar group)
  * Click the "+" (plus sign) in the upper left
  * Select XQuery Main Module
    * Note: if there are a lot of options available, you may need to select "nn more items (irrelevant)" at the bottom of the list to expand the full list)
  * Give the configuration a name
  * Select a main module XQuery source file in your project.  This is the code that will be run
  * Select a Datasource.  This specifies the hostname, port and credentials for MarkLogic
    * If a useable one is not available on the dropdown list, click Configure to define one.  You must choose a MarkLogic XCC datasource to be able to do MarkLogic debugging.
  * When you've chosen a debugging-compatible Datasource, a set of radios buttons will appear to select a Run Mode
  * Choose AdHoc, Invoke or Capture Appserver
    * For AdHoc, the source file you've selected will be run as an "eval".
      * The source file must be self contained.  If it does any imports, they must be relative to the root of the appserver, regardless of where the file may live in the source tree.  But breakpoints in included library modules will cause IntelliJ to hang, since it will not be able to find the library file in the IntelliJ project at the path reported by MarkLogic.
      * When debugging, request will run on the Task Server and any output it produces will be discarded.
    * For Invoke, you must additionally provide the full path of the appserver root in the IntelliJ project directory
      * (See note about paths, below)
      * The selected main module will be invoked by URI on the app server.
      * Breakpoints in libraries will work as expected, relative to the main module.
    * For Capture Appserver, you must identify the appserver you wish to capture for debugging
      * Captured appservers enter a special state where the next request started there will enter debug state before executing the first expression
      * Identify the appserver you wish to capture either by its port number, its serverid or its name (spelling and case must be exact)
      * The appserver defined by the DataSource you've selected is used by the debugging process, but the request you're debugging will run on the captured appserver
      * The appserver roots must be the same for both, since IntelliJ will map file paths from the request being debugged (on the captured appserver) to file paths relative to the Datasource used by the debugger.  If IntelliJ can't find the file referenced in the debugged request's stack, the debug process will hang.
      * You can also specify how long the debugger should wait (in seconds) for a request to start on the captured appserver.  The default is 120 seconds.
    * If you wish to send external variables to the request, define their names, namespaces, types and values.
      * Any external variables defined must have values provided, even if they're never used.  This is more strict than MarkLogic requires - it's happy if you never reference an undefined external.  This pre-check is required for technical reasons of the debugger.
      * On MarkLogic, you can define external variables in library modules, but this is not considered good practice.
* Run XQuery
  * Clicking Run (green triangle) will execute the chosen XQuery main module on MarkLogic.  Any output will be displayed in a semi-structured form similar to QConsole.  This is text-based for now.  XML is pretty-printed, but not collapsable (yet).
  * Clicking Debug (green bug icon) will execute the chosen main module on the Task Server in debug mode and start it.
    * The code will begin running and stop at the first breakpoint (if any).
    * When stopped at a breakpoint, the current stack can be examined and any variables in scope will be displayed along with their type (it may be necessary to switch to the non-Console tab).
  * When running in Capture Appserver mode the chosen appserver will be attached to and the debugger will wait
    * Execute a request on that appserver in the usual way, via an HTTP request or XCC connection.
    * The request will be held in debug mode before the first expression and the IntelliJ debug window will highlight the first expression of the module
      * Note that this first breakpoint may seem non-sensical, usually the first code line of the first function.  This is because of the way expression trees are mapped to line numbers.  This will be refined in future version.  Click Step or Run to advance execution.

Note that IntelliJ goes a hard kill on debugged processes when they throw an exception or you stop them.  This does not always give the plugin a chance to cleanup the state of the connection to MarkLogic.  For normal debugging, one or more processes may be left in a suspended state on MarkLogic.  The plugin will cancel any such requests it finds when it starts a new debug session.  When doing Capture Appserver debugging, it is possible that an appserver might be left in a blocked state.  Attempts are made to clean this up as well, but sometime things may get wedged.  Additional buttons may be added in future versions to explicitly clean this up.  For now, it may be occasionally be necessary to manually tidy up.

## Note About Paths

There is a presumption with this plugin that your MarkLogic appserver will be configured to run code directly from the IntelliJ project source tree.  The appserver root need not point at the top of the tree, but the root should be inside the project.  The IntelliJ debug process depends on being able to find the source file referenced by a breakpoint when it stops.

Because the file trees known to MarkLogic (its appserver root) and IntelliJ (its project tree) are not usually exactly the same, a means of mapping between them is needed.  This is handled by defining a path in the Run Configuration that tells the plugin where MarkLogic's notion of the module tree starts on the local file system.  This let's the plugin adjust paths going in and coming out.

For example, if a local IntelliJ project is at ```/users/sally/projects/bigproject``` and it contains a sub-directory ```src/xquery``` which contains the code to be run on MarkLogic.  Configuring the appserver on MarkLogic to point to ```/users/sally/projects/bigproject/src/xquery``` as its module root lets it run directly from the code being edited.

But inside MarkLogic, that path is simply ```/``` and some a file there, say ```foo.xqy``` would be referred to as ```/foo.xqy```.  This is the path that MarkLogic will report when a breakpoint at line 35 in that file is reached.  By setting the path of the appserver root in the plugin, it can map ```/foo.xqy``` (reported by MarkLogic) to ```/users/sally/projects/bigproject/src/xquery/foo.xqy``` (which is the path of the file on the local filesystem).

It is not absolutely necessary that MarkLogic actually be pointing to the same source tree, but it is essential that they match.  For example, if the MarkLogic appserver is running from a modules database, you can use a local copy of the code as long as the mapping still lines up correctly.

