Prefabs are used to combine multiple objects into a single-reusable package.

### Creating Prefabs
Prefabs can be created by selecting an object in the scene and clicking "Compile". This will copy the selected object, all children objects, and any linked data into a new prefab. A new prefab can also be created by clicking "Create" which will make a basic block. Prefabs can also contain other prefabs, which also stores a copy of any objects/data. Prefabs are structured the same way as a zone except can not contain environments or zone settings. 

### Modifying Prefabs
Modifying a prefab will change all prefab instances linked to the prefab in the scene. The prefab can be be modified by clicking "edit". Each prefab contains their own copy of the objects/data, so changing one prefab will not influence other prefabs. Adding or removing materials inside a prefab may reset painted instances inside the scene. Saving in prefab edit mode will also save the containing zone file.


### Prefab Instances
Prefab instances are objects that bring the prefab into the scene. Just like any other object, they can have their own motion, cloning, and effects components. Prefab Instances have the following attributes:
* **Prefab Link** - The prefab that is loaded into the scene. Many prefab instances can be linked to one prefab
* **Time Offset** - Optional offset of the time of all objects loaded by the prefab. It will behave the same way as the original prefab, only X seconds in the future (or past if negative). Only visible if prefab contains any time graphs.

Special Features:

* **Scale** - Scaling a prefab instance will scale all sizes and distances within the prefab. This also includes particles.

* **Materials** - Painting a "part" of the prefab instance will override the matching material within the prefab. Painting "full" will change override all materials in the prefab. Each prefab instance can have a different painting pattern without influencing the linked prefab or other instances.

* **Bounding Box** - When selected prefabs instances will show the bounding box of all objects within the prefab.

* **Self-Contained** - Objects created by the prefab link can't be referenced by other objects in the scene and trying to attach an object to them will only attach to the prefab instance. This means if a prefab contains a moving platform and you want another object to move on the platform you should either edit the linked prefab or decompile the prefab instance and then link the object to the moving platform.

*Edit* - This is a a shortcut for clicking on the linked prefab and hitting edit. Changes will be shown in all linked instances (not just the selected one).

*Decompile* - This allows you to copy all the components from a prefab into the scene. It will apply any overridden materials and the overridden scale. This will also create copies of the data objects (materials, shapes, etc) so it generally shouldn't be used multiple times on the same prefab. It will also convert the prefab instance into an invisible/non-collidable block so any components added to the prefab instance will be maintained.