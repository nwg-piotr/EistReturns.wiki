# Linux

## Dual Intel/Nvidia graphics
There is a bug in JavaFX for Linux, which may cause insane refresh rates on some hardware configurations (mostly hybrid Intel/Nvidia graphics). This should never happen, as the game code includes a [workaround](https://stackoverflow.com/a/45827990/4040598) to the problem. However, if it happens to you, it will cause high resources consumption and poor graphics quality. To make sure, press the "F" key while in game or on the intro screen. You should see FPS values about 60.

One way or another, if you've got an Nvidia/Optimus laptop, you probably need to use [Bumblebee](https://github.com/Bumblebee-Project/Bumblebee) `optirun` / `primusrun` in the command line. Just edit the `eist-returns.desktop` and `eist-editor.desktop` shortcuts, adding `optirun` to the `exec=` line:

    #!/usr/bin/env xdg-open
    
    [Desktop Entry]
    Version=1.0
    Type=Application
    Terminal=false
    Exec=optirun eist-returns
    Categories=Game;
    Comment=Arcade-puzzle game
    Icon=/usr/share/eist-returns/eist-returns.png
    Name=Eist returns