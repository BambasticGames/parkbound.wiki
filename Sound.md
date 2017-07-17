# Music

Currently the game supports one looping music track per zone. The music files are uploaded independently of the park and are downloaded when a entering the zone. All uploaded music tracks are available through Steam Workshop and are viewable on the "Music" tab the main editor menu. In order for a music file to show in your list of available tracks you must first subscribe to it through the music browser (or upload a track yourself by using the "Load From Disk" button).

Standard mp3 and ogg file types are supported as well as xm, mod, and s3m module files. You can create your own module files through programs like [MilkyTracker](http://milkytracker.titandemo.org/about/).


# Sound Effects

The game currently supports algorithmically created sound effects that can be created using the in game sound effect menu or can be imported/modified from files created by the standalone [sfxr application](http://www.drpetter.se/project_sfxr.html). For information about the different parameters see [this article](http://drpetter.se/article_sound.html) by Dr. Pettersson.


# Sound Instances

Dragging a sound effect to the scene will create a block with a Sound component with the following parameters:

* **Sound Link** - A link to the sound effect that will be played
* **Volume** - Maximum volume of the sound
* **Distance** - Radius of the emitter where the sound will be heard at 100%
* **Rolloff** - Radius past the distance where the sound will trail off to silence
* **[[Eventline]]** - When empty the sound will loop continuously. When set, the sound will be triggered on each event.

