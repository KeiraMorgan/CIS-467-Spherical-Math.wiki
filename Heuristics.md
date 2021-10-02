# 1. Exiting out of Tools

**Heuristic:** #3 User control and freedom

**Severity:** 3

**Problem:** When clicking any tool button,
`            unless the user manages to click the orange X in the lower left pane before it disappears (which is about 2 seconds),
             there is no apparent way to exit out of the tool. The only to way to exit is to either click another control,
             which immediately launches that control, or re click the original tool
             again and then click the orange X as it reappears again for a few seconds.

**Solution:** Leave the black and orange pane with the cancel X open indefinitely until the user 
              physically clicks it, or allow the user hit the "esc" key which also exits the current tool event.

# 2. Midpoint Tool, 0 valid objects

**Heuristic:** #3 User control and freedom

**Severity:** 2

**Problem:**  If the user activates the MIDPOINT tool,
              and there are currently no Line Segment objects on the sphere,
              the tool still activates as normal. Even though there aren't any objects,
              that are valid to select for a MIDPOINT. To a new user this can cause confusion.

**Solution:** 
* If there are not any Line Segment objects on the current sphere, then disable the 
             MIDPOINT tool from being selected. Still there, just greyed out or unclickable. 
* Another solution
             would be to when this scenario is in play and the user clicks the MIDPOINT tool, then instead of the normal
             black and orange tool tip pane appearing, have it be a message stating: "There aren't any valid line segment objects."
             This does not activate the MIDPOINT tool and the user does not enter the state of being in a tool.
             
# Basic Tools
## Create Point
## Create Line
## Create Line Segment
## Create Circle
# Construction Tools
## Midpoint
There must be at least one LINE SEGMENT object or else this tool should not be available. 
## Angle Bisector
Angle bisector is difficult to use. I haven't quit figured out how to use it.
## Antipodal Point
## Polar
## Tangents
## Perpendicular
## Point on Object
Can only be available if there is at least one LINE SEGMENT, LINE, or CIRCLE object on the sphere
## Intersection Objects(s)




