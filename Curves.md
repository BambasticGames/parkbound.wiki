Curves are used to convert an objects path and timing in the scene into data. Curves are not simply a list of points, rather they store how the object moves and where the objects would be on the curve at a certain time.

### Curve Data
A curve data object is used to store the the underlying data of a curve. It bundles a hierarchy of objects with their translation, rotation, motion components, and timelines into a single package. When using the "Set Object" button and clicking on a moving object in the scene it will copy the object motion data and any object it is linked to. Changing or deleting the scene object or any relevant data (such as a timeline) will not influence the copied Curve Data. Curve data can be updated after it has been set by using the "Set Object" button again time to replace the existing data. In order to use the curve data by other components you must first create a curve object.

### Curve
A curve object allows many components to use the same curve data while also applying the same custom attributes. Curves have no concept of segments and can be sampled accurately at any precision.

* **Time** - By default curves will be created with the same loop time of the curve data. Curves may use a portion of the full path by changing the time to be less than the total.

* **Normalization** - When unnormalized the curve will sample the data exactly as it was stored. This means an object may move faster (or stop completely) on some parts of a curve depending how it was created. When normalized, the curve data will be sampled at at approximately equal distances. The higher the number of samples the more equal the distances will be. The more irregular the motion the more samples will be required.

* **Scale** Stretches the curve on the X,Y,Z axis. This allows the curve to be scaled while still allowing curve shapes to be created with the same radius across the entire shape.

*Note*: The Curve Shape button is simply a shortcut to creating a new [[Capsule]] with a Capsule-Curve component linked to the selected curve.

### Curve Line
A curve line is a visualization of a curve in the scene. Curve lines have a special [[Line Draw]] component that draws the path of the curve rather than the path of it's own motion in the scene.