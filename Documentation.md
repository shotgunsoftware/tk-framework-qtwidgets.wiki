
The QT Widgets Framework contains a collection of QT UI Related modules:

- A delegates framework which makes it easy to build custom views inside QT's view classes. Typically
  used in conjunction with the Shotgun Model.
- A help popup module which makes it easy to deliver interactive documentation queues to users.
- A progress overlay module provides a standardized progress overlay widget which 
  can easily be placed on top of any other QWidget to indicate that work is happening
  and potentially report messages back to the user.

In the following documentation sections, each module is presented in detail with API
reference and code examples.













# Widget Delegate and Standard Widgets

The widget delegates module makes it easy to create custom UI experiences that are 
using data from the Shotgun Model. It also contains a set of standard widgets.

<center>
<img src='widget_overview.png' class='drop-shadow'>
</center>

If you feel that the visuals that you get back from a standard
`QTreeView` or `QListView` are not sufficient for your needs, 
these view utilities provide a collection of tools to help you quickly build
consistent and nice looking user QT Views. These are typically used in conjunction
with the `ShotgunModel` but this is not a requirement.

- The `WidgetDelegate` helper class makes it easy to connect a `QWidget` of
  your choosing with a QT View. The `WidgetDelegate` will use your specified 
  widget when the view is drawn and updated. This allows for full control
  of the visual appearance of any view.
- For consistency reasons we also supply a couple of simple widget classes
  that are meant to be used in conjunction with the `WidgetDelegate`. By
  using these widgets in your code you get the same look and feel as all
  other apps that use the widgets. 


QT allows for customization of cell contents inside of its standard view classes through the use of so called
*delegate* classes (see http://qt-project.org/doc/qt-4.8/model-view-programming.html#delegate-classes), 
however this can be cumbersome and difficult to get right. In an attempt to simplify the process of 
view customization, the Shotgun Utils framework contains classes for making it easy to plugin in standard `QWidgets`
and use these as "brushes" when QT is drawing its views. You can then quickly produce UI in for example the QT designer,
hook up the data exchange between your model class and the widget in a delegate and quickly have some nice custom 
looking user interfaces! 

<center>
<img src='widget_classes.png' class='drop-shadow'>
</center>

The principle is that you derive a custom delegate class from the `WidgetDelegate` that is contained in the framework.
This class contains for simple methods that you need to implement. As part of this you can also control the flow of 
data from the model into the widget each time it is being drawn, allowing for complex data to be easily passed from 
Shotgun via the model into your widget.
For consistency, the framework also contains a number of standard widgets. Using these will provide you with a 
consistent looking set of visual components.


The following example shows some of the basic around using this delegate class with the Shotgun Model.

```python

# import the shotgun_model and view modules from the shotgun utils framework
shotgun_model = tank.platform.import_framework("tk-framework-shotgunutils", "shotgun_model")
shotgun_view = tank.platform.import_framework("tk-framework-shotgunutils", "shotgun_view")


class ExampleDelegate(shotgun_view.WidgetDelegate):
    """
    Shows an example how to use a shotgun_view.ListWidget in a std view.
    """

    def __init__(self, view):
        """
        Constructor
        """
        shotgun_view.WidgetDelegate.__init__(self, view)
        
    def _create_widget(self, parent):
        """
        Returns the widget to be used when creating items
        """
        return shotgun_view.ListWidget(parent)
    
    def _on_before_paint(self, widget, model_index, style_options):
        """
        Called when a cell is being painted.
        """        
        # extract the standard icon associated with the item
        icon = model_index.data(QtCore.Qt.DecorationRole)
        thumb = icon.pixmap(512)
        widget.set_thumbnail(thumb)

        # get the shotgun query data for this model item     
        sg_item = shotgun_model.get_sg_data(model_index)   

        # get values and populate widget
        version_str = "Version %03d" % sg_item.get("version_number")            
        created_str = sg_item.get("created_at")            
        desc_str = sg_item.get("description")        
        author_str = "%s" % sg_item.get("created_by").get("name")
        
        header_str = "<b>%s</b>" % (version_str)
        body_str = "<b>%s</b> &mdash; %s<br><br><small>%s</small>" % (author_str, desc_str, created_str)
        widget.set_text(header_str, body_str)

    def _on_before_selection(self, widget, model_index, style_options):
        """
        Called when a cell is being selected.
        """
        # do std drawing first
        self._on_before_paint(widget, model_index, style_options)        
        widget.set_selected(True)        
            
    def sizeHint(self, style_options, model_index):
        """
        Base the size on the icon size property of the view
        """
        return shotgun_view.ListWidget.calculate_size()
             
```

The next section contains the detailed API reference for the delegate system.




## Class WidgetDelegate API Reference

Convenience wrapper that makes it straight forward to use
widgets inside of delegates.
This class is basically an adapter which lets you connect a 
view (`QAbstractItemView`) with a `QWidget` of choice. This widget
is used to "paint" the view when it is being rendered. 
This class can be used in conjunction with the various widgets found
as part of the framework module (for example list_widget and thumb_widget).
You use this class by subclassing it and implementing the three methods
`_create_widget()`, `_on_before_paint()`, `_on_before_selection()` and `sizeHint()`.

Note! In order for this class to handle selection correctly, it needs to be 
attached to the view *after* the model has been attached. (This is to ensure that it 
is able to obtain the view's selection model correctly.)

### WidgetDelegate Constructor

Class constructor.

**Constructor Parameters** 

* `QWidget view` - The view upon which the delegate should operate.


### \_create_widget()

This needs to be implemented by any deriving classes.
Should return a `QWidget` that will be used when grid cells are drawn.
        
```
delegate_obj._create_widget( parent )
```

**Parameters & Return Value** 

* `QWidget parent` - QWidget to parent the widget to.
* **Returns:** QWidget that will be used to paint grid cells in the view.
        
        

### \_on_before_paint()

This needs to be implemented by any deriving classes.
This is called just before a cell is painted. This method should configure values
on the widget (such as labels, thumbnails etc) based on the data contained
in the model index parameter which is being passed.
        
```
delegate_obj._on_before_paint( widget, model_index, style_options )
```

**Parameters & Return Value** 

* `QWidget widget` - The QWidget (constructed in `_create_widget()`) which will 
  be used to paint the cell.
* `QModelIndex index` - QModelIndex object representing the data of the object that is about to be drawn.
* `QStyleOptionViewItem style_options` - QStyleOptionViewItem object containing specifics about the 
  view related state of the cell.
        
        


### \_on_before_selection()

This needs to be implemented by any deriving classes.
This method is called just before a cell is selected. This method should 
configure values on the widget (such as labels, thumbnails etc) based on the 
data contained in the model index parameter which is being passed.


```
delegate_obj._on_before_selection( widget, model_index, style_options )
```

**Parameters & Return Value**

* `QWidget widget` - The QWidget (constructed in `_create_widget()`) which will 
  be used to paint the cell.
* `QModelIndex index` - QModelIndex object representing the data of the object that is about to be drawn.
* `QStyleOptionViewItem style_options` - QStyleOptionViewItem object containing specifics about the 
  view related state of the cell.









## Class ListWidget and ThumbWidget API Reference

The `ListWidget` and `ThumbWidget` classes are simple standard building blocks that you can use in your views to 
present lists with thumbnails and action menus. They are suitable for horizontally scrolling
collections of items such as Shots, Assets or Notes.

<center>
<img src='widget_overview.png' class='drop-shadow'>
</center>


### ListWidget/ThumbWidget Constructor

Class constructor.

**Constructor Parameters** 

* `QObject parent` - Parent object.


### set_actions()

Adds a list of `QActions` to add to the actions menu for this widget.

```
widget_obj.set_actions( actions )
```

**Parameters & Return Value**

* `list actions` - List of QActions to be added to this widget's action menu


### set_selected()

Adjust the style sheet to indicate selection or not

```
widget_obj.set_selected( selected )
```

**Parameters & Return Value**

* `bool selected` - Indicates if the widget should appear to be selected or not.

### set_thumbnail()

Assign a thumbnail to the widget. The pixmap must be 100x100 or it will appear squeezed.

```
widget_obj.set_thumbnail( pixmap )
```

**Parameters & Return Value**

* `QPixmap pixmap` - Icon to assign.


### set_text()

Populates the widget text

```
widget_obj.set_text( header, body )
```

**Parameters & Return Value**

* `str header` - Header text
* `str body` - Body text


### calculate_size()

Returns the size suitable for this widget.

```
widget_obj.calculate_size()
```

**Parameters & Return Value**

* **Returns:** QSize value.



# Help Popup Window

<center>
<img src='help_overview.png' class='drop-shadow'>
</center>

The help popup is a window which presents a series of help images to the user,
typically displayed at startup to help introduce new feature or a new application
to a user. The information is presented as an interactive slide show where the user
can easily navigate between sides.

<center>
<img src='help_aspects.png' class='drop-shadow'>
</center>

You simply provide it with a list of transparent bitmaps sized 650x400 and it will
create a slideshow with animated transitions and a link to the bundle's associated
documentation (retrieved from the manifest).

The `help_screen` module contains a single method that takes care of everything.
Simply create the number of 650x400 images that you want and export them as transparent
pngs and ensure that the background is transparent (this is not a strict requirement,
but it will most likely look strange with a non-transparent background). Add the 
images to the QT resource section of your app and then execute the following code
to launch the help screen:

```python

# example of how the help screen can be used within your app code

# import the module - note that this is using the special
# import_framework code so it won't work outside an app
help_screen = sgtk.platform.import_framework("tk-framework-shotgunutils", "help_screen")

# generate pixmaps of the help screen resources we want to display
help_pix = [ QtGui.QPixmap(":/res/help_1.png"), 
             QtGui.QPixmap(":/res/help_2.png"), 
             QtGui.QPixmap(":/res/help_3.png"),
             QtGui.QPixmap(":/res/help_4.png") ] 

# get the current app object
app = sgtk.platform.current_bundle()

# get the current QT UI window 
window = current_dialog_object.window()

# and present the help screen. This is a non-blocking call 
# and the application flow will continue
help_screen.show_help_screen(self.window(), app, help_pix)

```







# Progress Overlay

<center>
<img src='overlay_overview.png' class='drop-shadow'>
</center>

The progress overlay module provides a standardized progress overlay widget which 
can easily be placed on top of any other QWidget to indicate that work is happening
and potentially report messages back to the user. Once you have instantiated and 
placed it on top of another widget, you can execute various methods to control its state.


```python

# example of how the overlay can be used within your app code

# import the module - note that this is using the special
# import_framework code so it won't work outside an app
overlay = sgtk.platform.import_framework("tk-framework-shotgunutils", "overlay_widget") 

# now inside your app constructor, create an overlay and parent it to something
self._overlay = overlay.ShotgunOverlayWidget(my_widget)

# now you can use the overlay to report things to the user
try:
   self._overlay.start_spin()
   run_some_code_here()
except Exception, e:
   self._overlay.show_error_message("An error was reported: %s" % e)
finally:
   self._overlay.hide()
```

Please note that the example above is crude and for heavy computational work we recommend
an asynchronous approach with a worker thread for better UI responsiveness.

## API Reference

### ShotgunOverlayWidget Constructor

```
ShotgunOverlayWidget(parent)
```

**Constructor Parameters** 

* `QWidget parent` - Parent object.
                                        

### start_spin()

Show a spinner animation.

```
overlay_obj.start_spin()
```

**Parameters & Return Value** 

* `QWidget parent_widget` - A QWidget object on top of which any progress overlays will be rendered.



### show_error_message()

Display an error message centered on the overlay.

```
overlay_obj.show_error_message(msg)
```

**Parameters & Return Value** 

* `str msg` - Error message to display


### show_message()

Display a message centered on the overlay.

```
overlay_obj.show_message(msg)
```

**Parameters & Return Value** 

* `str msg` - Message to display


### show_message_pixmap()

Display a pixmap centered on the overlay

```
overlay_obj.show_message_pixmap(pixmap)
```

**Parameters & Return Value** 

* `QPixmap pixmap` - Pixmap to display

### hide()

Hides the overlay.

```
overlay_obj.hide(hide_errors=True)
```

**Parameters & Return Value** 

* `bool hide_errors` - If this flag is set to false, the hide operation will only
  hide the overlay in case no errors have been reported.
   

   
   

   