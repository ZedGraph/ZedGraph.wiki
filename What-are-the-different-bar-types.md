## What are the different bar types?

ZedGraph provides for a variety of bar chart options, each of which can be horizontal or vertical, and plotted against [different types of axes](How is BarItem affected by AxisType).  There are three different fundamental bar types which are each classes derived from [CurveItem](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_CurveItem.htm):

[![](200px-baritem.png)](baritem.png)
[***BarItem***](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_BarItem.htm)

The basic bar type.  The bars extend from the zero line on the value axis in either the positive or negative direction.  These bars can be formatted in several ways (see the BarType described below).  The width of each bar is set according to available space, and depending on whether or not the base axis is an [ordinal](What does 'Ordinal' mean) type.

[![](200px-hilowbaritem.png)](hilowbaritem.png)
[***HiLowBarItem***](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_HiLowBarItem.htm)

Similar to a BarItem, but this bar type uses the Z value from the [PointPair](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_PointPair.htm) to determine the base of the bar.  The width of the bars is set by the Size property in points (1/72nd inch).  This bar type does not employ the 'BarType' setting for the GraphPane, e.g., these bars do not cluster.

[![](200px-errorbaritem.png)](errorbaritem.png)
[***ErrorBarItem***](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_ErrorBarItem.htm)

Similar to a HiLowBarItem (also uses the Z value to determine the bottom of the bar), except that the bar is rendered as a vertical line with an optional symbol at the top and bottom.  This bar type does not employ the 'BarType' setting for the GraphPane, e.g., these bars do not cluster.

The [BarItem](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_BarItem.htm) type bar can be rendered in a variety of formats, depending on the setting of [GraphPane.BarSettings.Type](http://zedgraph.sourceforge.net/documentation/html/P_ZedGraph_BarSettings_Type.htm) as follows:

[![](200px-bartype_cluster.png)](bartype_cluster.png)
[BarType.Cluster](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_BarType.htm)

This is the default mode, in which the bars are drawn clustered together around each base data value.  For example, if you have three BarItem's on the same chart, there will be three bars in each cluster at each data point (this assumes the base values are the same, or the base axis is an ordinal type).

[![](200px-bartype_stack.png)](bartype_stack.png)
[BarType.Stack](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_BarType.htm)

In this mode, the bars are stacked (values are accumulated) on top of each other at each base value.

[![](200px-bartype_overlay.png)](bartype_overlay.png)
[BartType.Overlay](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_BarType.htm)

In this mode, the bars are drawn overlaying each other, with each bar starting from the zero line on the value axis.  The bars are drawn in the order they appear in the CurveList, so a shorter bar can be completely obscured by a taller one.

[![](200px-bartype_sortedoverlay.png)](bartype_sortedoverlay.png)
[BarType.SortedOverlay](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_BarType.htm)

This is the same as the BarType.Overlay, except the drawing order is sorted such that at each base value, the shorter bars appear in front of the taller bars.

[![](200px-bartype_percentstack.png)](bartype-percentstack.png)
[BarType.PercentStack](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_BarType.htm)

This is similar to BarType.Stack, except that the bars are stacked proportionately so that they always add up to 100%.

[![](200px-bartype_clusterhilow.png)](bartype-clusterhilow.png)
[BarType.ClusterHiLow](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_BarType.htm)

This is a clustered bar chart that also uses the Z values from the PointPairs to determine the base of the bars.

Note that [BarItem](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_BarItem.htm) is the only bar that uses the [GraphPane.BarSettings.Type](http://zedgraph.sourceforge.net/documentation/html/P_ZedGraph_BarSettings_Type.htm) property.

Each of the bar types can be arranged in vertical or horizontal format. In ZedGraph terminology, the axis that determines the bar height (Y axis for vertical bars) is called the value axis, and the axis that determines the bar position (X axis for vertical bars) is called the base axis.  Bars are vertical by default, but the setting is controlled with the [GraphPane.BarSettings.Base](http://zedgraph.sourceforge.net/documentation/html/P_ZedGraph_BarSettings_Base.htm) property as follows:

[BarBase.X](http://zedgraph.sourceforge.net/documentation/html/P_ZedGraph_BarSettings_Base.htm):
(default mode) Vertical bars where the X value determines the bar position and the Y value determines the height.  If [BarItem.IsY2Axis](http://zedgraph.sourceforge.net/documentation/html/P_ZedGraph_CurveItem_IsY2Axis.htm) is true, then the Y2 axis will determine the height.  The BarItem also has a [YAxisIndex](http://zedgraph.sourceforge.net/documentation/html/P_ZedGraph_CurveItem_YAxisIndex.htm) property so it is compatible with multiple Y/Y2 axes.

[BarBase.Y](http://zedgraph.sourceforge.net/documentation/html/P_ZedGraph_BarSettings_Base.htm):
Horizontal bars where the Y value determines the bar position and the X value determines the height.  The BarItem also has a [YAxisIndex](http://zedgraph.sourceforge.net/documentation/html/P_ZedGraph_CurveItem_YAxisIndex.htm) property so it is compatible with multiple Y/Y2 axes.

[BarBase.Y2](http://zedgraph.sourceforge.net/documentation/html/P_ZedGraph_BarSettings_Base.htm):
Horizontal bars where the Y2 value determines the bar position and the X value determines the height.  The BarItem also has a [YAxisIndex](http://zedgraph.sourceforge.net/documentation/html/P_ZedGraph_CurveItem_YAxisIndex.htm) property so it is compatible with multiple Y/Y2 axes.