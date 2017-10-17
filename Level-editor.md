## File system

The level editor allows to redefine each of the 40 levels. You can replace them all or just modify selected levels. Your sets may be exported / imported as .zip files.

All the user-defined data are stored in the `/Home/user/.EistReturns` hidden folder. Enter `levels` to see the content:

![User folder](http://nwg.pl/eist/wiki/user_folder.png)

If you have not yet defined own levels, you'll only see the `editor-data` folder here. It'll contain sample data copied from the built-in Level 3. While using the Level editor you don't necessarily need to deal with the `.EistReturns` folder, however you may want to delete it to bring the game to out-of-the-box state. You should also know the files naming rules in case you want to replace some graphics with your own pictures. Each level must contain pictures as below:

### File names

- _amulet.png_ - artifact animation, 8 frames side-by-side;
- _board.png_ - the game board bitmap;
- _door_h.png_ - door bitmap, horizontal;
- _door_v.png_ - door bitmap, vertical;
- _exit_closed.png_ - exit bitmap, closed;
- _exit_open.png_ - exit bitmap, open;
- _key.png_ - key bitmap;
- _ladder_h.png_ - ladder bitmap, horizontal;
- _ladder_v.png_ - ladder bitmap, vertical;
- _ornament.png_ - ornament animation, 8 frames side-by-side.

Please find example source images [here](https://github.com/nwg-piotr/EistReturns/tree/master/samples). Draw your own stuff and export to .png format.

You don't have to care about the .dat files. They're all maintained by the editor.

## User levels

The Eist returns game has always 40 levels(*). As you open the game, it searches the user folder first. User-defined levels, if found, will override built-in levels. You don't have to define all the 40 levels. If the certain user level was not found, the game opens the default one of the same number.

_(*) While building your own version you can change the value [in the code](https://github.com/nwg-piotr/EistReturns/blob/30c0d185b56f0773574d29bb94bb4b10d23e061d/src/game/Utils.java#L77). However, if you want the number > 40, remember to add additional levels to `/resources/levels`._ 

## Editing levels

What you see in the editor, represent the content of the `/home/user/.EistReturns/level/editor-data` folder.

![Level editor](http://nwg.pl/eist/wiki/editor1.png)

Use game objects icons to displace them on the board. Watch the hint below for object-specific tips.

Use the menu (bottom-right) button to enter testing mode.

Use the upper toolbar to perform file operations or open the Tools window.

- _Import built-in level_ - copies a selected default level to the Level editor;
- _Save editor state_ - save the changes you made to the board; this will also be done before testing the level;
- _Open user level_ - opens a previously saved, user-defined level;
- _Save as user level_ - saves current editor content as a selected user level;
- _Tools_ - displays the...

## Tools window

![Tools window](http://nwg.pl/eist/wiki/tools.png)

- _Exit editor_ - closes the Level editor;
- _Delete user level_ - deletes a selected user-defined level;
- _Clear user levels_ - deletes all user-defined levels;
- _Import user levels_ - imports a set from an external .zip file;
- _Export user levels_ - exports all user-defined levels to an external .zip file;
- _Name your levels_ - adds a custom name to your set;
- _Upload a bitmap_ - imports a .png file to the editor; you must obey the [[naming rules|Level-editor#file-names]], or the file will stay invisible to the editor;
- _Close_ - closes the Tools window.

**Note:** importing levels and clearing levels, as well here, as in the game, will clear current scores.