## General

Debugging XQuery code with this plugin is done out-of-process, as regular Java debugging is, which means that when code is run for debugging that a separate JVM process is started.  The code under test is run in that process and the main IntelliJ IDE process controls the slaved JVM via a standardized JVM debugging protocol.

Because MarkLogic is not Java and runs as a standalone server process it is not possible to slave it in the usual way.  So the plugin implements a proxy that runs in the slaved JVM and passes through commands to the Debugger API on MarkLogic.  This generally works fine, but it is possible for the proxy and the request running on MarkLogic to get out of sync.  This usually happens when debugging is stopped early (such as by clicking the stop button).  The main IntelliJ process may just kill the proxy JVM which can leave a request stopped in debug state on MarkLogic indefinitely.

When starting a new debug session the plugin will cleanup any lingering stopped requests when possible.  A similar condition can happen with captured appservers and the plugin will try to clean that up as well.  But there are some scenarios where manual intervention may be required.  In future versions we hope to minimize this problem where possible.

## Expressions, Line Numbers and Breakpoints

XQuery code on MarkLogic is parsed to produce an *expression tree*, which is the output of the *static analysis phase*.  It is this expression tree which is interpreted at run time.  Expression trees can be cached and re-used if the original source file has not changed (this is why invoking code is better that doing an eval, expression trees can be cached using the module URI as a key).

### Expressions

When an XQuery module is analyzed a tree of expressions is created.  Each expression contains an operation (what the expression is about), zero or more parameters and the line number in the source where it occurs.  MarkLogic runs a request by traversing its expression tree and evaluating each expression in turn.  Internally, the expression evaluator goes through three states for each expression: about to execute, executing, and finished executing.  It is in the first and third states that a request can be intercepted.  The executing state is usually waiting for a builtin library function to complete.

The MarkLogic debugger API uses these evaluator cut-points to set breakpoints and to step in/step out/step over expressions (the same evaluator hooks are used by the Profiler and other internal functions). XQuery debugging, at least on MarkLogic, only operates on expressions and every expression has a unique ID.

### Line Numbers 

The MarkLogic Debugger API provides a means of requesting all the expression IDs that occur on a given line number.  When setting a breakpoint in the IntelliJ editor, the plugin receives an event that identifies the selected line.  It then requests the expression IDs for the selected line.  There are typically several expressions associated with any given line number and expressions can span several lines.  Expressions are hierarchical so many are contained within other expressions, all of which are "on" the same line.  It's also possible for several sibling expressions to be defined on the same line.  The sequence of expressions on a line occur from widest to narrowest scope (outer to inner) and in occurrence order at the same level (left to right).

A non-obvious side-effect of the line number to expression mapping is that setting a breakpoint on a line with no expression, such as is the case before the first function, will actually set the breakpoint at the first expression that occurs after that, which may be several lines away.  This is expected and the IDE will do the right thing when running.  A future version may improve this to adjust the visual breakpoint location.

### Breakpoints

As a pragmatic heuristic, when requesting a breakpoint on a line the plugin chooses the last (rightmost) expression ID.  This is usually the right thing to do, but some times may not be what's desired.  In many cases it is possible re-arrange the source to isolate expressions so that they can be picked for breakpoint setting.  But it is not always possible to select outer expressions that contain sub-expressions.

In future versions we may add a dialog to select from any of the available expressions on a selected line.  This will make it easier to stop on entry/exit of functions, forexample.  Currently, attempting to set a breakpoint on a function selects the first expression inside the function.

### Idiosyncrasies

Because of the way MarkLogic builds and evaluates expressions, it does not dispatch simple constant expressions via the usual interceptor mechanism.  What this means is that you cannot set a breakpoint on a constant expression, such as ```let $MAXVALUE := 1000```.  Variables assigned with constant values will show up in the stack as expected, however, when execution halts at a breakpoint (under the Debugger tab).

The MarkLogic Debugger, as noted, lets you hook into both the start and end of an expression.  The plugin usually stops at the end of an expression, but the API only provides the line number of the beginning of an expression.  Most of the time this is not a problem, but in some cases the displayed breakpoint may appear to be misplaced.  Future versions may improve this by more accurately placing the visual breakpoint location at the end of expressions.

When debugging XQuery in either the AdHoc or Invoke run modes, the request will execute in MarkLogic on the Task Server (in the background) rather than on the appserver defined by the run configuration. This is necessary so that the plugin can issue commands on the defined appserver to control the request being debugged.  Generally this will not cause any problems, but because the request is running in the background, under the debugger, any output produced by the query will be discarded.

When using the Capture Appserver run mode, the captured request will halt before the first expression in the request tree.  This outermost expression contains all other expressions and because of the way line numbers are assigned to expressions during static analysis, the first line of this top expression will be the smallest line number of any sub-expression.  When control returns to IntelliJ and it displays the current breakpoint location, the highlighted line may seem randomly placed near the top of the source.  This is expected behavior and we will attempt to improve it in future versions.  Simply clicking the Step Over button will move the breakpoint highlight to the first executable expression.
