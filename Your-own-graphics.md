All the graphics in the game uses the .png format. Each object on each level (except for the Eist himself and teleports), may be replaced with some user-drawn graphics. Read [[Editing levels|Level-editor#user-levels]] to find out how to upload files to the editor. You will find some source graphics in .svg format in the [samples folder](https://github.com/nwg-piotr/EistReturns/tree/master/samples).

Pay attention to the fact, that each animated object in the game consists of 8 frames, side by side:

![Artifact](http://nwg.pl/eist/wiki/amulet.png)

Another thing to remember: Eist starts falling down as soon, as a black pixel is detected below his center. Do not use another color than ARGB 255, 0, 0, 0 to fill out the empty space. Do not exceed the 1, 1 and 26, 17 points while drawing the path.

![Artifact](http://nwg.pl/eist/wiki/board.png)

If it comes to the path background: you can draw here whatever you want, but use of repeatable tiles contributes to better graphics performance.

