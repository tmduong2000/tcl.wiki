1) make sure two files **loggerExt.tcl** and **pkgIndex.tcl** and your current working Tcl script.  If those files don't exist, then download those files and then copy to your working directory.

2) place snippet code before using configureLogger api in your Tcl script

<pre>
package require Tcl
package require logger

lappend ::auto_path .
package require loggerExt
namespace import ::loggerExt::*

# -----------------
# your script here
</pre>
.