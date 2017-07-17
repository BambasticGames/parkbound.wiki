Materials control how the objects in the scene are rendered. Each object has its own list of materials that correspond to each part of its shape. See [[Shapes]] for more information about parts. 

Materials are applied by painting objects in the scene. The paint brush can be used to paint individual parts (such as the individual faces of a cube) while the paint roller can be used to paint the entire object. Prefabs follow different rules to allow for easier swapping of color pallets, see the [[Prefab]] page for more information.

While materials are mainly used to change the objects color, there are also a variety of other options that can be used to change how an object is rendered:

 * **Diffuse** - Color of an objects surface. Also controls the transparency when Opacity is unchecked.

 * **Specular** - The color of light that is reflected off an objects surface (set to black to have no specular)

 * **Opacity** - By default materials are solid (Opaque) and do not allow light travel through. Unchecking this box will make the material transparent and the transparency slider will become available on the diffuse color.

 * **Emissive** - When checked the material will rendered as the diffuse color and ignores environment lighting. Will still be influenced by the environmental fog.

 * **Visibility** - Controls how the polygons are rendered. By default only polygons facing the camera will be rendered. This means if the camera is directly inside a cube the player will be be able to see out of it. 

 * **Emits Shadows** - If unchecked material will not emit shadows on other objects

 * **Receives Shadows** -  If unchecked material will not receive shadows from objects


## Special Material Types

 * **Changing Material** - Allows the material to change diffuse colors over time.

 * **Random Material** - Allows to customize a range of diffuse colors that are randomly generated for each part.