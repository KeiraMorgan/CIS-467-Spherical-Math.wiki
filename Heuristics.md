# 1. Midpoint
**Heuristic:** #3 User control and freedom\
**Severity:** 3\
**Problem:** This button is clickable when there aren't any valid objects to click on the sphere to create this object.\
**Solution:** This button should only be clickable if there is at least one LINE SEGMENT object on the sphere.

# 2. Point Distance
**Heuristic:** #3 User control and freedom\
**Severity:** 3\
**Problem:** This button is clickable when there aren't any valid objects to click on the sphere to create this object.\
**Solution:** This button should only be clickable if there is at least two POINT objects on the sphere.

# 3. Point on Object
**Heuristic:** #3 User control and freedom\
**Severity:** 3\
**Problem:** This button is clickable when there aren't any valid objects to click on the sphere to create this object.\
**Solution:** This button should only be clickable if there is at least one LINE SEGMENT, LINE, or CIRCLE object on the sphere.

# 4. Line Segment Length
**Heuristic:** #3 User control and freedom\
**Severity:** 3\
**Problem:** This button is clickable when there aren't any valid objects to click on the sphere to create this object.\
**Solution:** This button should only be clickable if at least one LINE SEGMENT object is on the sphere.

# 5. Angle Bisector
**Heuristic:**#3 User control and freedom\
**Severity:** 3\
**Problem:** This button is clickable when there aren't any valid objects to click on the sphere to create this object.\
**Solution:** This button should only be clickable if at there as least one MEASURE_ANGLE object on the sphere.

# 6. Exiting out of Tools

**Heuristic:** #3 User control and freedom

**Severity:** 3

**Problem:**\
When clicking any tool button,
unless the user manages to click the orange X in the lower left pane before it disappears\
(which is about 2 seconds), there is no apparent way to exit out of the tool.\
The only to way to exit is to either click another control,\
which immediately launches that control, or re click the original tool\
again and then click the orange X as it reappears again for a few seconds.\

**Solution:** Leave the black and orange pane with the cancel X open indefinitely until the user 
              physically clicks it, or allow the user hit the "esc" key which also exits the current tool event.

# 7. Move Objects
**Heuristic:**\
#3 User control and freedom\
**Severity:** 3\
**Problem:** The MOVE_OBJECTS button is clickable when there aren't any objects on the sphere to move.\
**Solution:** This button should only be clickable if at there as least one object on the sphere.

# 8. Coordinates
**Heuristic:**\
#3 User control and freedom\
**Severity:** 3\
**Problem:** The COORDINATES button is clickable when there aren't any objects on the sphere to ask the coordinates of.\
**Solution:** This button should only be clickable if at there as least one object on the sphere.

# 9. Create Measurement from Slider
**Heuristic:**\
#3 User control and freedom\
#5 Error prevention\
**Severity:** 4\
**Problem:** When a MEASUREMENT object is created using the "Create" button in the "SLIDER" drop down, there is no delete button, and therefore no way to delete it.\
**Solution:** Add a delete button to the MEASUREMENT object.

# 10. Delete
**Heuristic:**\
#3 User control and freedom\
**Severity:** 3\
**Problem:** When there aren't any objects on the sphere the DELETE button is still available to click.\
**Solution:** Make the DELETE button unclickable if there aren't any valid objects on the sphere.


problem 	location	heuristic	severity	solution
A slider can't be deleted	Objects -> Slider	User Control and freedom	3	Add ability to delete sliders
There is no scoll bar in the obects tab which forces the user to minimize tools at the top to see the bottom	Objects -> Slider	Consistancy and Standards	2	Add scoll bar
Opening either docs (the question mark) or settings discards unsaved changes	Header	User control and freedom	4	Automatically stash unsaved changes and reload them after returning to the main display
It's not clear how to return to the main display after opening the docs or settings page	Docs and settings pages	User control and freedom	3	Add a back or exit button
Resetting the sphere can't be undone	Sphere display	User control and freedom	3	Include resetting the sphere in the undo list
It is somewhat difficult to see which tool is selected	Tool panel	Visibility of system status	1	Change the tool highlight to make it more visible
The snackbar tips disappear too quickly to read	Clicking on a tool	Help and documentation	1	Increase the time the tips are displayed
Switching between tools quickly can cause an error and the new tool is not selected	Tool panel	Error prevention	2	???
The size of the box that displays the sphere isn't adjustable	Sphere display	Consistency and standards	1	Allow the user to adjust the size of the sphere display 
Attempting to laod a construction, results in an invalid command format error.	Saved Constructions	Error prevention	5	Fix invalid command
There doesn;t appear to be a way to save a construction dispite there being a saved construction menu	Saved Constructions	Consistency and standards	3	Add ability to save constructions
The menu button (three horizontal lines in the upper left corner) doesn't do anything	Header	Consistency and standards	4	Add functions to the menu or remove the button
There is no explaination of what an expression is or how to use that tool	Objects -> Expression	Help and documentation	3	Add tooltips and examples to show intended function
There are no common keyboard shortcuts like ctlr-z for undo 	Everywhere	Consistency and standards	1	Add keyboard shortcuts
