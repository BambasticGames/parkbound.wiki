Timed graphs are created as data objects to animate the scene and untimed graphs appear as attributes in various components. Graphs use points which each have an interpolation (set linear by default). Interpolations change how values are produced between the selected point and the next point (or the end of the graph if non exists). All graphs can be mirrored or inverted which is useful for maintaining symmetry.

## Timed Graphs

### Timeline
Timelines use a series of lines to produce values between [0,1] across a period of time. Components can use these values to change an objects behavior over time. For example, an oscillator can be set to move between (0,0,0) and (0,15,0) and link to the timeline to figure out how the object is moved between these values. If the timelines maximum value is 0.5 the oscillator will never travel to point (0,15,0) and instead will only move to (0,7.5,0).

### Eventline
Eventlines are used to trigger events over a period of time. Components link to eventlines to know when they should be activated. For example, when to activate sound effects, particle effects, and screenshaking. Each point on the eventline (when not set to zero) results the triggering of an event. When the point has a value greater than one it will create additional events between itself and the next point as defined by the interpolation.

## Untimed Graphs

### Shapeline
Shapelines are the same as timelines except they have no time related attributes. They are used to produce values between [0,1] between an implied beginning and end. For example, when defining the radius of a capsule between its first point on the bottom and last point on the top. Shapelines have a "repeat" attribute that will repeat the timeline X times to make repeating patterns.


### Distribution Line
Distribution Line are the same as eventlines except they have no time related attributes. They are used to define how values are distributed between an implied beginning and an end. For example, defining how many and where divisions on a ramp shape would be.