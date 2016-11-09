#11/03/2016#
We turned in our first Design Specification yesterday. Today we had our first talks about how we are going to build the actual components the we had in that specification.
We decided that we will probably need the following classes:
* Object
* Frame
* Timeline
* Color Pallet (later)
* MainWindow (already pre built)

###Tasks For this week###
* **Look through the past Tower Animator project or any complete functioning QT project to understand how it works.**
 * How information is passed between classes
 * How data gets from the class to the user interface files
* Research File I/O and everything we need to be able to successfully parse through it programatically.
 * Someone needs to obtain one of the .tan2 files that they use for the actual tower lights show from Dr. Rinker
* Research QT Draw and Painter functions/classes so that we can decide which ones we want/need to use.
* Research Q-Bitmap and Q-pixmap to figure out how we are going to represent the location data of the frames and objects.
* **Create Class Diagrams**
 * Timeline
 * Frame
 * Object

###White Board###
![](https://drive.google.com/uc?export=download&id=0BxSKxmok92wyZlNoeE81WThycDg)

#11/07/2016#
We decided to meet on Monday instead of Tuesday since Bolden was not in class.
This meeting was a strategic one where I proposed my ideas on each of the classes we will need and also proposed a list of semi isolated tasks that could be completed in groups of 1 or 2 efficiently. Those tasks will be added to the issues page and I will assign the proper people to them once I have time.

Basically what we talked about was how we are going to break down the classes into two separate types.
###View Classes###
that are modified versions of the QGraphicsView QListView and QTableView classes. I had already created AnimationGraphicsView as a prototype to show off how it will work.
###Data Storage Classes##
such as Settings, Object, Frame, and Timeline. That will handle storage of the (x,y) coordinates of the various graphics objects we want to keep track of, in addition to any other important variables we would like to save.

Here is a list of the classes we came up with so far:
* MainWindow
 * Initializes the window and all the other required constructors
* AnimationGraphicsView
 * Handles all interaction function in the animation window
 * Such as object grouping and creation.
 * Ability to load info from FrameObject quickly into the View when switching between frames in the timeline.
* Custom QGraphicsView for frames or timeline (or both)
 * Similar to AnimationGraphicsView
 * Handles frame viewing manipulation and time syncing
 * Implements some sort of abillity to scroll through frames based upon a timeline.
* Custom QListView for objects that populate the AnimationGraphicsView
 * Communicates with AnimationGraphicsView and AnimationObject
* Custom QForumView
 *Must be able to display and edit info in the currect selected AnimationObject.
* AnimationObject (storage)
 *A storage class that holds a linked list of (x,y) and color info for the pixels in each GraphicsItemGroup in the AnimationGraphicsView
* FrameObject (storage)
 *A storage class that holds a linked list of (x,y) locations of all of the AnimationObjects in the AnimationGraphicsView
* TimelineObject(storage)
 *A storage class that holds a list of FrameObjects along with time information for each one.
Seconds per frame.

###Tasks###
Here are all the tasks from that google doc with peoples names in (parenthesis) on the ones they agreed to handle.

* Figure out how to use Doxygen (Andrew)
* File Read/Write (Colton and Alex)
 * Read .tan2 file and create a timeline for the project that contains the proper objects and frames. 
 * Create a file type to save .animator file that preserves all the frames, all the objects, and all the global settings that are in the current project.6789
  * Convert object groups into linked list of coordinates.
 * Write to a .tan2 format
 * Creating the view for browsing file system
* Animation Window (Dustin)
 * Handle tool bar for mouse tools such as draw, erase, move tools
 * Handle creation of pixels(QQraphicsRectItem and objects(QGraphicsItemGroup) through the custom GraphicsView class using the mouse
* Create custom QObjectClass or QModel to represent frames, objects, and timelines (storage classes)
 * For use with object list below
 * Decide between item or model classes
* Timeline/Frame Management (Lydia and Hannah)
 * Create a custom GraphicsView class that can display the information stored in the AnimationObject storage class.
* Object List/manual manipulation
 * Using the AnimationObject Storage class, populate a list view that allows for selection and layer priority
 * Ability to manually enter values for coordinates and colors (colorwheel), etc in the box below the list.
* Settings menu (Brandon)
 * Create a popup window that allows for customization of global variables like grid size and pixel size, etc.
* Preview player - .tan2 file
 * Create a small player that can play the current .tan2 file of the project with music.
* Hotkeys
 * Handle all keyboard shortcuts
 * Possibly make it based upon which window is currently selected
 * Ctrl+ <button> type hotkeys

###White Board###
![](https://drive.google.com/uc?export=download&id=0BxSKxmok92wyOWxKWG5ST212TFU)

