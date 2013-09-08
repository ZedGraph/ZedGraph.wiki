***NOTE: The code on this page is for ZedGraph version 4.***  You can view the code for [version 5 here](Edit the Context Menu).


Oftentimes there is a need to modify, remove, or add context menu items to customize the ZedGraphControl context menu.  This is handled by the [ZedGraphControl.ContextMenuBuilder event](http://zedgraph.sourceforge.net/documentation/ZedGraph.ZedGraphControl.ContextMenuBuilder.html) as described below.

The context menu in the ZedGraphControl is built "on-the-fly" each time the user right clicks in the GraphPane area.  Just after the context menu is constructed, but before actually displaying the menu, ZedGraphControl will pass control to any subscribers to the [ContextMenuBuilder](http://zedgraph.sourceforge.net/documentation/ZedGraph.ZedGraphControl.ContextMenuBuilder.html) event.  This gives you the opportunity to edit the menu before it gets displayed.  A ContextMenuBuilder uses the [ContextMenuBuilderEventHandler](http://zedgraph.sourceforge.net/documentation/ZedGraph.ZedGraphControl.ContextMenuBuilderEventHandler.html) delegate, which looks like this:

```csharp
public delegate void ContextMenuBuilderEventHandler(ZedGraphControl control, ContextMenu menu, Point mousePt);
```

* control : A reference to the ZedGraphControl instance in which the menu will be displayed
* menu : A reference to the already-constructed context menu class
* mousePt : A Point structure indicating the mouse location at the time the context menu was activated (typically, where the right-click action occurred)

To edit the context menu, first subscribe to the ContextMenuBuilder event.  You can do this in the Forms designer in Visual Studio by right clicking on the ZedGraphControl in the form, select "properties", click the little yellow "lightning bolt" to get a list of events, click in the empty box to the right of ContextMenuBuilder, and hit enter.  This will add ContextMenuEventHandler template to your code.  If you are not using the designer, you can just add the following event to your code at the same point where you first construct the graph (typically in the Form_Load method):

```csharp
zedGraphControl1.ContextMenuBuilder += new ZedGraphControl.ContextMenuBuilderEventHandler( MyContextMenuBuilder );
```

Note that the above assumes that the name of your ZedGraphControl is 'zedGraphControl1'.

Next, either edit the template provided by the Forms designer, or add a template if you are not using the designer as indicated below.

## Removing or Disabling an Existing Menu Item

This code removes the menuitem "Set Scale to Default" from the context menu.  If you just want to disable the item instead of removing it, comment out the "MenuItems.Remove" method call, and uncomment the "item.Enabled = false" statement.

```csharp
private void MyContextMenuBuilder( object sender, ContextMenu menu, Point mousePt )
{
   foreach( MenuItem item in menu.MenuItems )
   {
      if ( item.Tag == "set_default" )
      {
         // remove the menu item
         menu.MenuItems.Remove( item );
         // or, just disable the item with this
         //item.Enabled = false; 

         break;
      }
   }
}
```

The item.Tag information was added ***after** ZedGraph release version 4.3.  This Tag information is actually the stringID information used internally to identify the localized strings to accomodate multiple languages.  The following stringID's are used:

StringID | Menu Item
--- | ---
copy | Copy
page_setup | Page Setup...
print | Print...
save_as | Save Image As...
set_default | Set Scale to Default
show_val | Show Point Values
undo_all | Undo All Zoom/Pan
unzoom | Un-Zoom, Un-Pan, Undo Scroll

***Note that the these Tags will only work if you are using a version of ZedGraph newer than version 4.3 (4.3 won't work), and it must be a version that is released under .Net 2.0 (since older versions don't have a MenuItem.Tag property).  As an alternative, for prior versions you can just check the menu Text instead of the menu Tag like this:

```if ( item.Text == "Set Scale to Default" )```

The drawback of this method is that it becomes language-specific.

### Add a New Menu Item to the Context Menu

To add a brand new item to the context menu, your code would look something like this:

```csharp
private void MyContextMenuBuilder( object sender, ContextMenu menu, Point mousePt )
{
   int count = menu.MenuItems.Count;
   
   // create a new menu item
   MenuItem menuItem = new MenuItem();
   // assign an index to the item
   menuItem.Index = count;
   // This is the text that will show up in the menu
   menuItem.Text = "Do Something Special";
   // This is the user-defined Tag so you can find this menu item later if necessary
   menuItem.Tag = "my_special_tag";
   // Add a handler that will respond when that menu item is selected
   menuItem.Click += new System.EventHandler( DoSomethingSpecial );
   // Add the menu item to the menu
   menu.MenuItems.Add( menuItem );
}
```

And the handler that responds when the menu item is selected would look something like this (this presumes that your ZedGraphControl is called zedGraphControl1):

```csharp
protected void DoSomethingSpecial( object sender, System.EventArgs e )
{
   // do something here.  For example, remove all curves from the graph
   zedGraphControl1.GraphPane.CurveList.Clear();
   zedGraphControl1.Refresh();
}
```

