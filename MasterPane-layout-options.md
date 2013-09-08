***NOTE: The code on this page is for ZedGraph version 5.***  You can view the code for [version 4 here](MasterPane Layout Options v4).

The [MasterPane](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_MasterPane.htm) class is a collections class designed to handle multiple [GraphPane](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_GraphPane.htm) instances that are grouped together in an organized way.  See the [[MasterPane Handling Multiple Graphs]] page for a detailed description of MasterPane class usage.

The MasterPane class has its own [PaneBase.Rect](http://zedgraph.sourceforge.net/documentation/html/P_ZedGraph_PaneBase_Rect.htm), representing the area that the MasterPane is allowed to use.  The MasterPane class can then size the GraphPane's within the collection to fit within that PaneRect area.  MasterPane provides a [SetLayout](http://zedgraph.sourceforge.net/documentation/html/Overload_ZedGraph_MasterPane_SetLayout.htm) method for arranging the GraphPane's. This method has a number of overloads for flexibility.  Demonstration of the various modes are displayed below.

Note that some layout modes are designed for a specific number of GraphPanes (e.g., PaneLayout.ExplicitCol23).  If more GraphPane's are included in the MasterPane collection than the layout can handle, the remaining GraphPanes will not be properly laid out, and will most likely just sit on top of other GraphPanes.

## MasterPane Margins

The [MasterPane](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_MasterPane.htm) has a total of 5 margins that can be individually adjusted.  Each of these are expressed in units of Points (1/72nd inch), but are scaled according the normal CalcScaleFactor logic in ZedGraph.  For the ZedGraphControl, the left, right, top, and bottom margins are initially set to zero, so that the single default GraphPane occupies the full area of the MasterPane.

Property | Description
--- | ---
MasterPane.Margin.Left | Gets or sets the margin space between the left edge of the MasterPane.PaneRect, and the leftmost GraphPanes.
MasterPane.Margin.Right | Gets or sets the margin space between the right edge of the MasterPane.PaneRect, and the rightmost GraphPanes.
MasterPane.Margin.Top | Gets or sets the margin space between the top edge of the MasterPane.PaneRect, and the topmost GraphPanes.
MasterPane.Margin.Bottom | Gets or sets the margin space between the bottom edge of the MasterPane.PaneRect, and the bottommost GraphPanes.
MasterPane.Margin.All | (Set only) Sets all four of the above margin properties (top, left, right, bottom) to the same value.
MasterPane.InnerPaneGap | Gets or sets the space in-between the individual GraphPanes.


Below are the various options for layouts using the [MasterPane.SetLayout](http://zedgraph.sourceforge.net/documentation/html/Overload_ZedGraph_MasterPane_SetLayout.htm) method:

## PaneLayout Enumeration Usage Examples

The following layouts are achieved by calling the [MasterPane.SetLayout](http://zedgraph.sourceforge.net/documentation/html/M_ZedGraph_MasterPane_SetLayout_3.htm) method with a [PaneLayout](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_PaneLayout.htm) enumeration value.  For example:
```
master.SetLayout(g, PaneLayout.SquareColPreferred);
```

For ZedGraph versions 4.3.1 and newer, the 'SquareColPreferred' mode is a default, and an overload is provided as follows:
```
master.SetLayout(g);
```


[![](120px-master_squarecolpreferred6.png)](master_squarecolpreferred6.png) ***PaneLayout.SquareColPreferred***

```master.SetLayout(g, PaneLayout.SquareColPreferred);```

This is the default pane layout mode.  It will arrange the panes as close to square as possible, but it will add an extra column if needed.  Therefore, the number of columns will always be the same as, or one more than, the number of rows.

[![](120px-master_squarerowpreferred6.png)](master_squarerowpreferred6.png) ***PaneLayout.SquareRowPreferred***

```master.SetLayout(g, PaneLayout.SquareRowPreferred);```

This mode will arrange the panes as close to square as possible, but it will add an extra row if needed.  Therefore, the number of rows will always be the same as, or one more than, the number of columns.


[![](120px-master_forcesquare.png)](master_forcesquare.png) ***PaneLayout.ForceSquare***

```master.SetLayout(g, PaneLayout.ForceSquare);```

This mode will always arrange the panes in a square with the same number of rows as columns (2x2, 3x3, etc.).  It will leave empty spots if there is not an even square number of panes available.  In this case, the whole bottom row is empty since there are only 6 GraphPanes.


[![](120px-master_squarecolpreferred8.png)](master_squarecolpreferred8.png) ***8 graph example***

This is just an example of a graph with 8 GraphPanes that can't form a square.  Therefore, a blank space is left out of a 3x3 arrange.  For 8 GraphPanes, this is the arrangement you would get from SquareColPreferred, SquareRowPreferred, and ForceSquare modes.


[![](120px-master_singlecolumn3.png)](master_singlecolumn3.png) ***PaneLayout.SingleColumn***

```master.SetLayout(g, PaneLayout.SingleColumn);```

This mode arranges all the GraphPane's in a single column as shown.



[![](120px-master_singlerow3.png)](master_singlerow3.png) ***PaneLayout.SingleRow***

```master.SetLayout(g, PaneLayout.SingleRow);```

This mode arranges all the GraphPane's in a single row as shown.


[![](120px-master_explicitcol12.png)](master_explicitcol12.png) ***PaneLayout.ExplicitCol12***

```master.SetLayout(g, PaneLayout.ExplicitCol12);```

This mode is specifically set up for 3 GraphPanes.  The name stands for "columns explicitly specified, with 1 column in the first row and 2 columns in the second row".


[![](120px-master_explicitcol21.png)](master_explicitcol21.png) ***PaneLayout.ExplicitCol21***

```master.SetLayout(g, PaneLayout.ExplicitCol12);```

This mode is specifically set up for 3 GraphPanes.  The name stands for "columns explicitly specified, with 2 columns in the first row and 1 column in the second row".


[![](120px-master_explicitcol23.png)](master_explicitcol23.png) ***PaneLayout.ExplicitCol23***

```master.SetLayout(g, PaneLayout.ExplicitCol23);```

This mode is specifically set up for 5 GraphPanes.  The name stands for "columns explicitly specified, with 2 columns in the first row and 3 columns in the second row".


[![](120px-master_explicitcol32.png)](master_explicitcol32.png) ***PaneLayout.ExplicitCol32***

```master.SetLayout(g, PaneLayout.ExplicitCol32);```

This mode is specifically set up for 5 GraphPanes.  The name stands for "columns explicitly specified, with 3 columns in the first row and 2 columns in the second row".


[![](120px-master_explicitrow12.png)](master_explicitrow12.png) ***PaneLayout.ExplicitRow12***

```master.SetLayout(g, PaneLayout.ExplicitRow12);```

This mode is specifically set up for 3 GraphPanes.  The name stands for "rows explicitly specified, with 1 row in the first column and 2 rows in the second column".


[![](120px-master_explicitrow21.png)](master_explicitrow21.png) ***PaneLayout.ExplicitRow21***

```master.SetLayout(g, PaneLayout.ExplicitRow21);```

This mode is specifically set up for 3 GraphPanes.  The name stands for "rows explicitly specified, with 2 rows in the first column and 1 row in the second column".


[![](120px-master_explicitrow23.png)](master_explicitrow23.png) ***PaneLayout.ExplicitRow23***

```master.SetLayout(g, PaneLayout.ExplicitRow23);```

This mode is specifically set up for 5 GraphPanes.  The name stands for "rows explicitly specified, with 2 rows in the first column and 3 rows in the second column".


[![](120px-master_explicitrow32.png)](master_explicitrow32.png) ***PaneLayout.ExplicitRow32***

```master.SetLayout(g, PaneLayout.ExplicitRow32);```

This mode is specifically set up for 5 GraphPanes.  The name stands for "rows explicitly specified, with 3 rows in the first column and 2 rows in the second column".


## Rectangular Pane Layouts

Another overload for the [http://zedgraph.sourceforge.net/documentation/html/M_ZedGraph_MasterPane_SetLayout_2.htm MasterPane.SetLayout] method is of the form:
```MasterPane.SetLayout(g, rows, columns);```

in which you can specify the number of rows and columns in the layout.  In this mode, the SetLayout method just creates a rectangular grid as specified and places the GraphPanes in the grid.

[![](120px-master_row2col4.png)](master_row2col4.png) ***2 rows, 4 columns***

```master.SetLayout(g, 2, 4);```

The GraphPanes are laid out in a regular grid of 2 rows, with 4 columns in each row.


## Irregular Pane Layouts

Two more overloads of the SetLayout method are of the following forms:

[MasterPane.SetLayout](http://zedgraph.sourceforge.net/documentation/html/M_ZedGraph_MasterPane_SetLayout.htm)(Graphics g, bool isColumnSpecified, int[] countList);

[MasterPane.SetLayout](http://zedgraph.sourceforge.net/documentation/html/M_ZedGraph_MasterPane_SetLayout_1.htm)(Graphics g, bool isColumnSpecified, int[] countList, float[] proportions);


This mode allows you to specify either the number of rows with the number of columns in each row, or the number of columns with the number of rows in each column.  Further, the 'proportions' array allows you to specify the relative sizes of either the rows or columns.  The 'isColumnSpecified' parameter determine whether you are specifying the number of columns in each row (isColumnSpecified=true) or the number of rows in each column (isColumnSpecified=false).

* isColumnSpecified = true : the length of the 'countList' array is the number of rows
each value in the 'countList' array is the number of columns in each row
proportions is the relative height of each row
* isColumnSpecified = false : the length of the 'countList' array is the number of columns
each value in the 'countList' array is the number of rows in each column
'proportions' is the relative width of each column

The 'proportions' array is a series of floating point values that specify the relative heights or widths of the rows or columns, respectively.  For example, if proportions = { 1.0f, 2.0f, 3.0f } and isColumnSpecified is true, then the second row would be twice as high as the first row, and the third row would be three times as high as the first row.

[![](120px-master_expcol132.png)](master_expcol132.png) ***Columns Per Row Specified***

```master.SetLayout(g, true, new int[] { 1, 3, 2 });```

The number of columns per row is specified (e.g., isColumnSpecified=true).  Since there are 3 elements in the countList array, then there will be 3 rows.  The first row will have 1 column, the second row will have 3 columns, and the third row will have 2 columns.  Since no proportion array is specified, all three rows will have the same height.


[![](120px-master_exprow132.png)](master_exprow132.png) ***Rows Per Column Specified***

```master.SetLayout(g, false, new int[] { 1, 3, 2 });```

The number of rows per column is specified (e.g., isColumnSpecified=false).  Since there are 3 elements in the countList array, then there will be 3 columns.  The first column will have 1 row, the second column will have 3 rows, and the third column will have 2 rows.  Since no proportion array is specified, all three columns will have the same width.


[![](120px-master_exprow132prop213.png)](master_exprow132prop213.png) ***Rows Per Column Specified with Proportion***

```master.SetLayout(g, false, new int[] { 1, 3, 2 }, new float[] { 2f, 1f, 3f });```

The number of rows per column is specified (e.g., isColumnSpecified=false).  Since there are 3 elements in the countList array, then there will be 3 columns.  The first column will have 1 row, the second column will have 3 rows, and the third column will have 2 rows.  The total of the proportions array is 2+1+3 = 6.  Therefore, the first column will occupy 2/6ths, or 33% of the width, the second column will occupy 1/6th, or 17% of the width, and the third column will occupy 3/6ths, or 50% of the width.


## Customized Pane Layouts

Of course, you can manually set up any pane layout you wish, by manually setting the PaneRect for each [GraphPane](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_GraphPane.htm] in the collection.  One thing to keep in mind is that, when you call [SetLayout](http://zedgraph.sourceforge.net/documentation/html/Overload_ZedGraph_MasterPane_SetLayout.htm), the [ MasterPane](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_MasterPane.htm) will 'remember' the mode.  Therefore, if you later call MasterPane.Resize, it will re-apply the same layout using the new MasterPane.PaneRect size.  If your layout is customized, then the MasterPane.Resize() method will mess it up.  For the ZedGraphControl, MasterPane.Resize is called automatically in response to a Resize event.
