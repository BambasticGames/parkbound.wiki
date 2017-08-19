Park Bound uses a Y-up coordinate system, meaning the ground is on the X/Z axis and Y is facing towards the sky. The combination of an objects Translation, Rotation, and Scale creates an objects transform.

**Translation** - X, Y, Z position relative to object's parent or global transform if not attached.

**Rotation** - Rotation of an object on its local X, Y, and Z axis in degrees. These values are converted and stored as a [quaternion](https://en.wikipedia.org/wiki/Quaternion) but are displayed as Euler angles for easier use. This means the values may be displayed differently after reselecting an object, but will still result the same final rotation.

**Scale** - Local scale (size) of an object. Does not influence the scale of attached objects.