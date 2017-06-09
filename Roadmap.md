The Roadmap for the MarkLogic IntelliJ XQuery plugin.

Features Currently implemented:

* Debug a standalone XQuery module from IntelliJ (eval)
* Debug an XQuery main module, which may import library modules, when the IntelliJ source is mapped to the MarkLogic appserver.
* Debug an XQuery request by capturing a named appserver.
* Provide popup (Quick Documentation) API information within the API.

Features planned but not yet implemented

* Identify and "grab" a running request in MarkLogic for debugging.
* Profiling requests and providing structured, sortable results.
  * This should include activating the little-used Profile button in the Run group
* Searchable API function docs from a popup or menu item to lookup functions not (yet) referenced in the source.
* Finer grained selection and display of breakpoints in the source
* Provide Run Configurations to invoke XRay tests against XQuery code in the project
* Better display modes for output: structured, non text-based, collapsible XML display, triples, etc
* Better display of variables (structure, color, hierarchy, etc)
* Better bundled and context-sensitive documentation
* More robust cleanup.  Current implementation does not have a chance to cleanup state when run/debug processes are terminated.

Desirable features:

* Browsing and editing of content in MarkLogic
* Import/export/update QConsole workspaces
* Display of log output from requests
* Handling of non-XDM output types (RDF, JSON, tables, etc) (XCC limits this at the moment)
* Complete access to all the documents in the downloadable MarkLogic documentation bundle, including PDF guides and others, in context.
* XQJ compatibility.
* Compatibility with additional testing frameworks and tools.
* Support for running and debugging Javascript code on MarkLogic (Note: This plugin is XQuery language specific.  Different plugin(s) support Javascript, those may need to be changed or forked.)
* Better rendering of XML and HTML, clickable links, etc
