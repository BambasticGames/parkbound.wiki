Clones are used to create duplicates of an object tree in a scene. Clicking on a cloned object will automatically select the object that clone was created from since clones are not changeable directly.

### Surface
Creates a clone on each face of the shape the object is attached to. The clone's Y axis is set to the normal of the spawned face (a positive Y translation will push the clones out of its spawned face). Faces can be exuded by unchecking a part index, see [[Shapes]] for more information about parts.

### Grid
Creates a clones in a 1D, 2D, or 3D grid. The width, height, and depth control the distance total distance of the clone objects. If Center is checked for the axis then objects will be cloned with the the middle point of the axis set to the source object's initial transform. Otherwise clones objects will be extended in the positive X, Y, and Z axis.

### Trail
Creates clones of the object for t seconds in the past, where t is the time value of the eventline. Ignores eventline offset value.

### Curve
Creates clones of an object along a curve. Includes an optional Timeline that will move all clones objects along the curve.

### Detach
The detachable component creates clones at specific times defined by the eventline. These clones will spawn at the parents active transform but will not to move with the parent. If the object has no parent they will be spawned at (0,0,0). When a clone is spawned it has it's own internal world time starting at zero and then is destroyed after "Time" seconds. Objects with a detach component can not be directly selectable in the scene, however clicking on a clone will select the original (or selecting the object in the scene tree).

### Chain
Chains create clones that maintain equal distance between the object it is attached to and the object *that* object is attached to (its parent and its grandparent). If either the parent of the grandparent objects move, the spawned chain objects will move to adjust for the new positions. The Timeline is optional but when used will move the clones along the chain.