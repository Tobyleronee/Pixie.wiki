# WARNING: This page will be outdated very soon. Please do not commit to creating a level right now, as the core editor will entirely change very soon.


The Pixie Editor is made to be as simple as possible, such that anyone can pick it up and understand how it works quickly.
### <img width="268" height="464.5" alt="image" src="https://github.com/user-attachments/assets/11533a34-a876-4594-b885-33d00f76236a" /> 
The editor is split into two parts: the gameplay, and the bottom gameplay options.

# Options
To begin making a level, your first question should be to "what song should I use? How hard should my level be? What should it be called?", and the options menu allows you to choose all of those. Type in a name in the level name box (which defaults to unnamed), make a description, and choose a song. To select a song, press the "Song File" button and it will open your file explorer, in which you can select an mp3 or ogg file. From there, you can input the name and artist of the song.

The "Video File" button allows you to select an OGV or OGG video to display in the background of your track. This allows your track to be visually interesting. However, if you would rather change the background color, you may do so using the color picker. As of 0.1.1, the color cannot be changed mid-track, however there are plans to change that in a future update.

The Speed input supports up to 9,999. As of 0.1.1, the speed cannot be changed mid-level, yet this is planned to be changed in a future update. The default speed is 500, or 500 pixels per second.

The BPM input allows you to add visual lines based on your selected song's BPM. Pixie cannot determine a BPM on it's own, however, and you must use an external BPM finder or tapper.

The difficulty is simply convenience. As of 0.1.1, the difficulty does not have a display, nor does it affect anything in the import process, yet it will be used in future updates as a way to categorize levels into their difficulty tiers. However, as difficulty may be subjective to some, the creator(s) of the game will have full control to modify this value at any time.

The "Debug" check-box simply displays some developer information regarding your track. Typically, this is not very useful if you are just making a track, yet may help you understand the inner workings of the editor.

# Tile Selector & Gameplay
Once you've selected all your options, it's time to build gameplay. To place a tile, simply open the Tile Selector (via the arrow next to the options button) and click on a tile. The following tiles exist:
- The basic, "tap" tile
- A hold tile, which can have it's height modified and can be rotated.
- A flick tile, which can have it's arrow rotated
- _Any other tiles shown here are non-functional and will be added in a future update._

Once you've selected your tile, you can simply tap the main gameplay area and it will place. From there, you can drag it into other columns, or delete it by dragging it off-screen. To sync it to the music, press the play button to begin moving the Sync Bar (or Play Position). It will move at your selected speed, starting at the bottom of the screen based on how far you've scrolled. Clicking and dragging the Sync Bar allows you to more precisely sync your gameplay.

# Pause Menu
The pause menu allows you to change various options, save your track, exit, and more.
### Changelog
The changelog can be viewed by simply pressing the "!" button in the top left. This menu displays the latest update's features, bug fixes, and more.
### Options
The options menu includes some useful features, such as volume controls, FPS controls, and various editor tweaks. The experimental options, however, are just that: experimental. Use them with caution, as they have **not been playtested**.
### Playtest
As of 0.1.1, the playtest feature is unfinished, however there are plans to finish it in 0.1.2. This feature will be identical to how playing tracks will function outside of the editor, and will allow you to play your own track.
### Save and Quit & Save
These save your track. Your selected song gets copied into the user://music directory, in which it will later be loaded. The video file will be saved similarly in user://video. The level data itself will be saved into a large "SavedLevels.CFG" file.

# Exporting
Exporting your levels is extremely simple. By pressing the export button (which is a line with an arrow pointing up towards it), it will open your built-in file explorer. From there, select a folder (such as downloads, documents, or one of your own creation) in which your file can be saved. From there, it will be downloaded. A new folder with the name of your level will be saved in the selected directory, which contains "LevelData.JSON" and the file of the music you selected.

# Importing
Importing tracks is quite simple. In your created track browser, select the import button, and choose a directory. While importing directories that are not specifically Pixie tracks might not do anything, it is best to be careful when importing tracks.

# Understanding the .JSON
The JSON file is the heart of every level. It contains every detail in the level, from the individual tiles to the name. The following is how the .JSON is formatted.

`{`
	`"Level Data": {`
		`"Tile1": [`
			`1,`
			`1,`
			`0.0,`
			`0.0`
		`],`
		`"Tile2": [`
			`2,`
			`1,`
			`0.0,`
			`0.0`
		`],`
		`"Tile3": [`
			`3,`
			`0.0,`
			`0.0,`
			`0.0`
		`]`
	`},`
	`"Level Info": {`
		`"Artist": "Kevin Macleod",`
		`"Author": "Dev",`
		`"Description": "My new level, enjoy!",`
		`"Difficulty": "Easy",`
		`"Dust": 1.0,`
		`"Length": 0,`
		`"Name": "My New Level",`
		`"Song": "C:/Users/Pixie/Downloads/Fluffing-A-Duck.mp3",`
		`"SongFile": "Fluffing-A-Duck.mp3",`
		`"Speed": 750`
	`}`
`}`
## How Tiles are Saved:
Tile(ID): 
[Tile Type, Tile Attributes, Tile Position X, Tile Position Y]

# How the Level Info is saved
All of it, except for Song and SongFile, is saved exactly as it is in-game. If not explained in-game, **it has not been released yet**. Song refers to the exact path to the song, while SongFile refers to the name of the song.