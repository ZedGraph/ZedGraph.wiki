
The [IPointList](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_IPointList.htm) interface in ZedGraph is the interface the provides the data for each curve.  Normally, when you create a curve in ZedGraph via ```GraphPane.AddCurve()```, ```GraphPane.AddBar()```, etc. you either provide a [PointPairList](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_PointPairList.htm) or you provide arrays of doubles and ZedGraph creates a PointPairList for you.  A reference to this PointPairList is kept as part of the CurveItem class instance in order to maintain the data for that particular curve.  This PointPairList is actually just a class that implements the IPointList interface.  In fact, the [CurveItem](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_CurveItem.htm) class will happily use any class that implements IPointList.  This leads to lots of flexibility, since you can customize your own class to suit your needs.

The IPointList interface is very simple, requiring only three methods (one of which is the Clone() method for the ICloneable interface):

```csharp
public interface IPointList : ICloneable
{
   PointPair this[ int index ]  { get; }

   int Count { get; }
}
```

As you can see, you can provide any interface you like, so long as it provides an indexer that returns a PointPair for any given index, and a Count property that returns the number of points available.

## Using a custom collection

As an example, assume that you have a collection class that maintains a list of structs with the following information:

```csharp
public struct Sample
{
   public DateTime   Time;
   public double     Position;
   public double     Velocity;
}
```

This is a simple struct that keeps the time, position and velocity of some object at some measurement instance.  From this, we want to be able to plot a number of values, including some that are calculated from the stored data values themselves as follows:

* Time of Day
* Position
* Instantaneous Velocity
* Time since start of samples
* Average velocity since start

So, we make a enumeration that indicates a particular data type as follows:

```csharp
public enum SampleType { Time, Position, VelocityInst, TimeDiff, VelocityAvg };
```

Now we implement a custom collection class that implements IPointList:

```csharp
public class SamplePointList : IPointList
{
   // Determines what data type gets plotted for the X values
   public SampleType XType;
   // Determines what data type gets plotted for the Y values
   public SampleType YType;

   // Stores the collection of samples
   private ArrayList list;

   // Indexer: get the Sample instance at the specified ordinal position in the list
   public PointPair this[int index]
   {
      get
      {
         PointPair pt = new PointPair();
         Sample sample = (Sample) list[index];
         pt.X = GetValue( sample, XType );
         pt.Y = GetValue( sample, YType );
         return pt;
      }
   }

   public int Count
   {
      get { return list.Count; }
   }

   // Get the specified data type from the specified sample
   public double GetValue( Sample sample, SampleType type )
   {
      switch ( type )
      {
         case SampleType.Position:
            return sample.Position;
         case SampleType.Time:
            return sample.Time.ToOADate();
         case SampleType.TimeDiff:
            return sample.Time.ToOADate() - ( (Sample)list[0] ).Time.ToOADate();
         case SampleType.VelocityAvg:
            double timeDiff = sample.Time.ToOADate() - ( (Sample)list[0] ).Time.ToOADate();
            if ( timeDiff <= 0 )
               return PointPair.Missing;
            else
               return ( sample.Position - ( (Sample)list[0] ).Position ) / timeDiff;
         case SampleType.VelocityInst:
            return sample.Velocity;
         default:
            return PointPair.Missing;
      }
   }

   // Add a sample to the collection
   public int Add( Sample sample )
   {
      return list.Add( sample );
   }

   // generic Clone: just call the typesafe version
   object ICloneable.Clone()
   {
      return this.Clone();
   }

   // typesafe clone method
   public SamplePointList Clone()
   {
      return new SamplePointList( this );
   }

   // default constructor
   public SamplePointList()
   {
      XType = SampleType.Time;
      YType = SampleType.Position;
      list = new ArrayList();
   }

   // copy constructor
   public SamplePointList( SamplePointList rhs )
   {
      XType = rhs.XType;
      YType = rhs.YType;

      // Don't duplicate the data values, just copy the reference to the ArrayList
      this.list = rhs.list;
   }
}
```

This class has only four public properties:

* XData : Indicates the value type that will be plotted for X
* YData : Indicates the value type that will be plotted for Y
* Count : The number of available samples
* this[index] : gets a PointPair at the specified ordinal position, containing the particular data types that were specified with XData and YData

An important note to make is that, while this collection class only stores three different parameters (Time, Position, and Velocity), it actually will provide any of six different parameters to ZedGraph.  Also note that the copy constructor does not duplicate the data, it just keeps a reference to the original ArrayList.  Therefore, you can have multiple copies of this class, providing multiple curves to ZedGraph, but only one copy of the data points occupying memory.

Here's a code sample that demonstrates the use of the [SamplePointList](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_SamplePointList.htm):

```csharp
// Call this method from the Form_Load method
// If you are using the class library, you would need to create a new GraphPane to pass as 'myPane'
// If you are using the user control, just pass 'zedGraphControl1.GraphPane'
public void CreateChart( GraphPane myPane )
{
   myPane.Title.Text = "Demonstration of SamplePointList";
   myPane.XAxis.Title.Text = "Time since start, days";
   myPane.YAxis.Title.Text = "Postion (meters) or\nAverage Velocity (meters/day)";
   myPane.AxisFill = new Fill( Color.White, Color.FromArgb( 230, 230, 255 ), 45.0f );

   SamplePointList spl = new SamplePointList();

   // Calculate sample data points
   // starting position & velocity
   double d0 = 15.0;    // m
   double v0 = 5.2;     // m/d
   double acc = 11.5;   // m/d/d
   for ( int i = 0; i < 10; i++ )
   {
      Sample sample = new Sample();

      // Samples are one day apart
      sample.Time = new DateTime( 2006, 3, i + 1 );
      // velocity in meters per day
      sample.Velocity = v0 + acc * i;
      sample.Position = acc * i * i / 2.0 + v0 * i + d0;
      spl.Add( sample );
   }

   // Create the first curve as Position vs delta time
   spl.XType = SampleType.TimeDiff;
   spl.YType = SampleType.Position;
   LineItem curve = myPane.AddCurve( "Position", spl, Color.Green, SymbolType.Diamond );
   curve.Symbol.Fill = new Fill( Color.White );
   curve.Line.Width = 2.0f;

   // create the second curve as Average Velocity vs delta time
   SamplePointList spl2 = new SamplePointList( spl );
   spl2.YType = SampleType.VelocityAvg;
   LineItem curve2 = myPane.AddCurve( "Average Velocity", spl2, Color.Blue, SymbolType.Circle );
   curve2.Symbol.Fill = new Fill( Color.White );
   curve2.Line.Width = 2.0f;
   
   myPane.AxisChange( CreateGraphics() );
}
```

And the resulting sample graph:
[![](samplepointlist.png)](samplepointlist.png)

## IPointListEdit
The [IPointListEdit](http://zedgraph.sourceforge.net/documentation/html/T_ZedGraph_IPointListEdit.html) interface is an additional, optional interface that you may support in your custom IPointList class.  This interface adds ```Add()```, ```Remove()```, and ```Clear()``` methods to the collection class plus a 'set' property for the collection indexer.  This is not required by ZedGraph, but if you do provide IPointListEdit in your custom class, then the ```CurveItem.AddPoint()```, ```CurveItem.RemovePoint()```, and ```CurveItem.Clear()``` methods will be functional.
