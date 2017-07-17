Particles are 2D sprites that can be used to create visual effects in worlds. Particles do not directly interact with the player, however level designers can take advantage of invisible shapes to make particles appear to be collectible. While the particle emitters are synchronized between players the individual particles may differ.


* **Texture** - The image each particle displays when rendered
* **Blend Mode** - Changes how particles are displayed when rendered over other particles. Premultiplied blending will often look best for bright colors, but in order for transparency to work properly the particles must fade to black.
* **Billboard** - Will automatically be checked when using the Angular modifier. When checked particles will be rendered if any corner of the sprite is visible. When unchecked particles will only be rendered when the center of the particle is within the screen bounds (mainly noticeable on large particles). Billboard particles are more computationally expensive.
* **Duration** - Duration in milliseconds that particles are emitted. Most noticeable when particle instance is using an eventline.
* **Emissions/second** - Number of particles emitted in a second. Unlock to change emissions rate over the emitter duration.
* **Life** - Milliseconds each particle lives for. Unlock to change the particle life over the emitter duration.
* **Offset** - Number of milliseconds subtracted from particle life when spawned.  Unlock to change the particle offset over the emitter duration.
* **Spawn Shape** - Defines where the particles are spawned
* **Edges Only** - Particles will only be spawned at the edges of the spawn shape
* **Width,Depth,Height** - Scales the bounds of the spawn shape. Unlock to change the scale over the emitter duration.
* **Color** - Color of the particle over the particle life.
* **Transparency** - Transparency over particle life
* **Scale** - Size of particle over particle life


Particles can have any number of modifiers that influence how the particles move. Unlike most components they can have duplicates of the same modifier type.

**Modifiers**
* **Brownian** - Random motion of particle
* **Directional** - Motion of particle over X, Y, or Z axis. Will be altered by the particle instance transform on emission.
* **Centripetal** - Motion of particle away from the spawn point
* **Angular** - Spin of particle sprite (will force particle to be billboard)



# Particle Instance

Dragging a particle into the scene will create a particle instance. Each instance will share the same template.

* **Particle Link** - Specifies which particle to use
* **[[Eventline]]** - When empty the particle will loop continuously. When set, the particle emitter will be triggered on each event.

