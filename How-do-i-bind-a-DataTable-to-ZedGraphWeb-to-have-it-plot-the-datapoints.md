To bind a DataTable to ZedGraph.Web(in VB.Net) , You will have to populate the DataTable with values from the database before hand.

Assuming you have managed that, create a new DataSourcePointList variable, and assign the Datatable as the DataSource for the new DataSourcePointList variable.

Now, specify the column in the DataTable that is to be used as the DataSourcePointList.XDataMember( as the X-axis PointPair.X values). Repeat the same for the Y axis data values.

Now, create a curve by passing the DataSourcePointList as the PointList tothe AddCurve command, and redrawing the axes,as such:

```vb.net
Dim dspl As New DataSourcePointList
dspl.DataSource = ds1.Tables(0) (Assign DataTable here)

'Populate Data
dspl.XDataMember = "UserID"
dspl.YDataMember = "Efficiency"

'Draw Curve
Dim myCurve1 As BarItem

myCurve1 = myPane.AddBar("Efficiency", dspl, Color.DarkViolet) >> DataSourcePointList is dspl
masterPane.AxisChange()
```

Thats it. You're done :)
