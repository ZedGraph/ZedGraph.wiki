The ZedGraphWeb control supports two rendering modes; [```RenderMode.ImageTag```](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_RenderModeType.htm) and [```RenderMode.RawImage```](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_RenderModeType.htm).  Each has advantages and disadvantages as explained below:

## RenderMode.RawImage

This is the original mode that the [ZedGraphWeb control](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_Web_ZedGraphWeb.htm) used.  The advantage is that no file caching is required, but the disadvantage is that each graph must have its own aspx page that is separate from the main web page you are trying to display. An example of [RawImage mode in action](Use RenderMode.RawImage in a web page) is available.

## RenderMode.ImageTag

This newer mode for the [ZedGraphWeb control](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_Web_ZedGraphWeb.htm) eliminates the need to have a separate file (e.g., mygraph.aspx) for each graph that is independent of your actual web page file.  The disadvantage is that a caching directory is required, where temporary files will be stored (not much of a disadvantage, frankly).  An example of [ImageTag mode in action](Use RenderMode.ImageTag in a web page) is available.
