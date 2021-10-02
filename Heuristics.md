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

* Can only be available if there is at least one LINE SEGMENT, LINE, or CIRCLE object on the sphere
**Heuristic:** #3 User control and freedom\
**Severity:** 3\
**Problem:** This button is clickable when there aren't any valid objects to click on the sphere to create this object.\\
**Solution:** This button should only be clickable 



# 1. Template
**Heuristic:**\
#1 Visibility of system status\
#2 Match between the system and the real world\
#3 User control and freedom\
#4 Consistency and standards\
#5 Error prevention\
#6 Recognition rather than recall\
#7 Flexibility and efficiency of use\
#8 Aesthetic and minimalist design\
#9 Helps users recognize, diagnose, and recover from errors\
#10 Help and documentation\
**Severity:** __\
**Problem:** __\
**Solution:** __



# 1. Template
**Heuristic:**\
#1 Visibility of system status\
#2 Match between the system and the real world\
#3 User control and freedom\
#4 Consistency and standards\
#5 Error prevention\
#6 Recognition rather than recall\
#7 Flexibility and efficiency of use\
#8 Aesthetic and minimalist design\
#9 Helps users recognize, diagnose, and recover from errors\
#10 Help and documentation\
**Severity:** __\
**Problem:** __\
**Solution:** __



# 1. Template
**Heuristic:**\
#1 Visibility of system status\
#2 Match between the system and the real world\
#3 User control and freedom\
#4 Consistency and standards\
#5 Error prevention\
#6 Recognition rather than recall\
#7 Flexibility and efficiency of use\
#8 Aesthetic and minimalist design\
#9 Helps users recognize, diagnose, and recover from errors\
#10 Help and documentation\
**Severity:** __\
**Problem:** __\
**Solution:** __



# 1. Template
**Heuristic:**\
#1 Visibility of system status\
#2 Match between the system and the real world\
#3 User control and freedom\
#4 Consistency and standards\
#5 Error prevention\
#6 Recognition rather than recall\
#7 Flexibility and efficiency of use\
#8 Aesthetic and minimalist design\
#9 Helps users recognize, diagnose, and recover from errors\
#10 Help and documentation\
**Severity:** __\
**Problem:** __\
**Solution:** __



# 1. Template
**Heuristic:**\
#1 Visibility of system status\
#2 Match between the system and the real world\
#3 User control and freedom\
#4 Consistency and standards\
#5 Error prevention\
#6 Recognition rather than recall\
#7 Flexibility and efficiency of use\
#8 Aesthetic and minimalist design\
#9 Helps users recognize, diagnose, and recover from errors\
#10 Help and documentation\
**Severity:** __\
**Problem:** __\
**Solution:** __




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

## Angle Bisector
* There must be at least one MEASURE_ANGLE object on the sphere.
## Antipodal Point
## Polar
## Tangents
## Perpendicular

## Intersection Objects(s)
# Measurement Tools
## Line Segment Length
* Should only be available if there is at least one LINE SEGMENT object on the sphere.

## Measure Angle
## Coordinates
## Measure Triangle
## Measure Polygon




