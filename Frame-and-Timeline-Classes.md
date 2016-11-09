# Frame Attributes:
* List of Objects 
* Grid Height
* Grid Width
* Tower Height
* Tower Width
* Height of pixel (this will be separate)
* Width of pixel (this will be separate)
* Space between pixels
* Color of Tower outline (black)
* Location of Tower outline
* Duration of Frame (how long Frame will be displayed)

# Frame Operations:
* display_frame()
 * Display/show the entire grid
 * Display outline of the 10x4 tower
* display_tower()
 * Display/show the 10x4 tower within the Timeline object
 * Called by the Timeline object
* create_frame(arg=duration)
 * Creates an instance of the Frame object (constructor)
 * Populates frame with (0, 0, 0) 
* duplicate_frame(arg=*List of Objects, arg=duration)
 * Creates an instance of the Frame object
 * Populates frame with Objects from the List of Objects
* delete_frame()
 * Deletes an instance of the Frame object (destructor) 
 * Delete List of Objects for that Frame 
* add_object(arg=*Object)
 * Add an Object to the Frame (calls Object constructor)
 * Object is added to the List of Objects
* delete_object(arg=*Object)
 * Delete an Object from the Frame (calls Object destructor)
 * Object is deleted from the List of Objects

# Timeline Attributes
* Ptr to currentFrame
* Doubly linked list of Frames

# Timeline Operations
* display_timeline()
 * Display certain number of frames on both sides of *currentFrame
 * Call the Frame class's method: display_frame() within a loop to populate frames for Timeline 
 * Only display the Frames that have been created (no default Frames on Timeline)
* create_frame()
 * Call the Frame's class's method: create_frame()
 * Adds the Frame to the doubly linked list after the *CurrentFrame
* move_frame(arg=*currentFrame, arg=*destinationFrame)
 * Move currentFrame to desired location in Timeline and connect currentFrame's link to the Frame in front of it (destinationFrame)
* move_frames(arg=*firstFrame, arg=*lastFrame, arg=*destinationFrame)
 * firstFrame and lastFrame (with other Frames in between) are selected and moved to desired location in Timeline and connect firstFrame's link to the frame in front of it (destinationFrame)
* delete_frame(arg=*currentFrame)
 * Link Frame before currentFrame to Frame after currentFrame and vice versa (doubly)
 * Delete currentFrame from doubly linked list 
* delete_frames(arg=*firstFrame, arg=*lastFrame)
 * Link Frame before firstFrame to Frame after lastFrame and vice versa (doubly)
 * Loop from firstFrame to lastFrame and delete Frames