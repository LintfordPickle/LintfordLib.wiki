LintfordCore is able to play music files of type .ogg. The playback is controlled using the MusicController.
We must start by creating a meta data file which contains the file locations and names of all the music tracks we wish to load:

```json
{
	"AudioMetaDefinitions" : [
	
		{
			"soundname":"SOUND_MUSIC_SONG1",
			"filepath":"res//music//musicSong1.ogg"
		},

		{
			"soundname":"SOUND_MUSIC_SONG2",
			"filepath":"res//music//musicSong2.ogg"
		}
		
	]
}
```

We can then create an instance of the net.lintford.library.controllers.music.MusicController and instruct it to load the music files from the meta data file:

```java
@Override
protected void onLoadGLContent() {
    super.onLoadGLContent();

    final var lMusicManager = mResourceManager.audioManager().musicManager();
    lMusicManager.loadMusicFromMetaFile("res//audio//_meta.json");

    final var lMusicController = new MusicController(mControllerManager, lMusicManager, LintfordCore.CORE_ENTITY_GROUP_ID);
    lMusicController.nextSong();

}
```

The MusicController exposes the following methods to control playback:

```java
public void play() {
}

public void stop() {
}

public void pause() {
}

public void nextSong() {
}

public void prevSong() {
}

```



