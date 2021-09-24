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
