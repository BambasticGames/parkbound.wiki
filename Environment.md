Environments influence how objects are rendered inside the scene.

**Ambient** -  Ambient light is used to to give a surface color even if it's not facing the directional light. The darker the color, the less the light will influence the scene, with black producing no light.

**Directional Lights** - Emits light at a parallel direction in the scene at equal intensity. The darker the colors the less the light will influence the scene, with black producing no light. The first directional light is the shadow light and has a minimum pitch of 10 degrees. The following two lights are optional and may be face any direction.

**Fog** - Controls the color and distance objects will fade to. Objects will also become transparent as they reach the maximum fog distance and will blend into the sky color.

**Sky** - Controls the color of the sky.



### Environment Mixer
A level can transition between any number of environments using an environment mixer. Each attribute of the environment will be interpolated according to the linked [[Timeline]]. If one environment has more directional lights than another it will between interpolate itself and a solid black directional light at the same angle.