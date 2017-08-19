### Line Draw
Draws a line in the scene of the objects motion path for a defined duration and number of segments. It is useful to show for a complex objects moves in the scene.
* **Time** - The total time the objects path is sampled
* **Segments** - The number lines to draw in the path. The more segments the more detailed the path will be.
* **Colors** - Define how the path colors change between the first and last point

### Shake 
Shakes the player's screen to indicate an impact
* **Intensity** - How strong to shake the screen
* **Distance** - Radius of emitter where of maximum intensity
* **Rolloff** - Radius past the distance where the intensity will trail off to zero
* **Eventline** - Controls when the screen-shake should trigger

### Sound	
* **Sound Link** - A link to the sound effect that will be played
* **Volume** - Maximum volume of the sound
* **Distance** - Radius of the emitter where the sound will be heard at 100% volume
* **Rolloff** - Radius past the distance where the sound will trail off to silence
* **Eventline** - When empty, the sound will loop continuously. When set, the sound will be triggered on each event.