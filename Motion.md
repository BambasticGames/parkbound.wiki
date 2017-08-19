Motion components change an objects transform in the scene.

### Oscillate
Moves an objects on its local axis (X,Y,Z) units.

### Spin
Rotates an objects along its local X, Y, or Z axis.  Start is the starting angle in degrees and offset is the maximum angle in degrees the object is rotates.

### Orbit 
Moves the object in a circular motion on its parents X, Y, or Z axis at a constant radius. Start is the starting angle in degrees and Offset is the maximum angle in degrees the object orbits.

### Spline
Splines move an object on its local axis around a series of points. All splines have an implied (0,0,0) point. The first listed point creates segment between (0,0,0) and the given point.
* **Type** - The three types of splines are:
	* **Linear** - The object will travel in a linear path connecting each point.
	* **[Catmull-Rom](https://en.wikipedia.org/wiki/Cubic_Hermite_spline#Catmull.E2.80.93Rom_spline)** - A type of spline where the path will move through each point. 
	* **[Bezier](https://en.wikipedia.org/wiki/B%C3%A9zier_curve)** - A type of spline where the path will be contained by the control points.
* **Continuous** - If checked, the spline will have an additional segment between the last point and (0,0,0). It is similar to manually adding as the last point (0,0,0) except it will use the proper control points and will create a smoother path.
* **Normalized** - Required for Catmull-Rom splines and Bezier Splines to move at an approximately continuous rate along the path. The more irregularly the points are spaced out the more normalization samples are required. The higher the samples the more accurate the rate will be and more expensive the computation will be. Linear splines will automatically be perfectly normalized.
* **Timeline** - The objects position along the spline at any time.

### Resize
The object's scale is modified by adding the X, Y, and Z values to it's current scale. The values may be negative to shrink the object.

### Curve
The object moves along a [Curve](https://github.com/BambasticGames/parkbound/wiki/Curve).