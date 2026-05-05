The Pixie Editor is made to be as simple as possible.
### <img width="268" height="464.5" alt="image" src="https://github.com/user-attachments/assets/11533a34-a876-4594-b885-33d00f76236a" /> 
The editor is split into two parts: the gameplay, and the bottom gameplay options.

# Options
To begin making a level, your first instinct should be to ask "what song should I use? How hard should my level be? What should it be called?", and the options menu allows you to choose all of those. Type in a name in the level name box (which defaults to unnamed), make a description, and choose a song. To select a song, press the button next to the text that says "song" and it will open your file explorer, in which you can select an mp3 or ogg file. From there, you can input the name and artist of the song.

The Speed input supports up to 9,999. As of 0.0.9, the speed cannot be changed mid-level. The default speed is 500, or 500 pixels per second.

The difficulty is simply convenience. As of 0.0.9, the difficulty does not have a display, nor does it affect anything in the import process, yet it will be used in future updates as a way to categorize levels into their difficulty tiers. However, as difficulty may be subjective to some, the creator(s) of the game will have full control to modify this value at any time.

The Background color button, as of 0.0.9, simply changes the background. It does not export, nor does it import, although there is hope to change that in the future. There is also hope to add a background changing tile, as seen in the Tile Selector

# Tile Selector & Gameplay
Once you've selected all your options, it's time to build gameplay. To place a tile, simply open the Tile Selector (via the arrow next to the options button) and click on a tile. The following tiles exist:
- The basic, "tap" tile
- A hold tile, which can have it's height modified
- A flick tile, which can have it's arrow rotated

Once you've selected your tile, you can simply tap the main gameplay area and it will place. From there, you can drag it into other columns, or delete it by dragging it off-screen. To sync it to the music, press "play" to begin moving the Sync Bar (or Play Position). It will move at your selected speed, starting at the bottom of the screen based on how far you've scrolled. Clicking and dragging the Sync Bar allows you to more precisely sync your gameplay.

# Pause Menu
The pause menu, as of 0.0.9, is wildly unfinished, yet there's still some useful options and tools.
### Changelog
The changelog can be viewed by simply pressing the "!" button in the top left.
### Options
The options menu is currently not being used, however the options which will be placed in there are currently at the bottom of the pause menu. These settings include snapping tiles to the X and Y, following the Sync Bar with the camera, and enabling snapping while dragging to better visualize the placement of tiles.

# Exporting
Exporting your levels is extremely simple. By pressing the export button (which is a line with an arrow pointing up towards it), it will open your built-in file explorer. From there, select a folder (such as downloads, documents, or one of your own creation) in which your file can be saved. From there, it will be downloaded. A new folder with the name of your level will be saved in the selected directory, which contains "LevelData.JSON" and the file of the music you selected.

# Importing
To import a level, simply select the import button (which is a line with an arrow pointing downward towards it). This will open your file explorer, in which you can select a folder in which the level is saved. **PLEASE NOTE: DO NOT JUST SELECT ANY DIRECTORY. WHILE IT MAY DO NOTHING, IT HAS NOT BEEN THOROUGHLY TESTED AND MAY BREAK.**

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