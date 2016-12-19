![LMMS](https://lmms.io/lsp/download_file.php?file=7286&name=icon.png)
# LMMS
LMMS is an open source, multi-platform Audio Workstation that is used to create music and sound effects for basically anything you need.

##Installation
###Linux
Depending on your distribution you may install it through your package manager. LMMS is in most repositories.

```sudo apt install lmms```

or

```sudo pacman -S lmms```

etc.
###For Mac and Windows
https://lmms.io/download/

#Creating Audio
##Getting started
LMMS is fairly easy to get started on creating audio. 
The first things that you will need to do is set up the environment with the plugins that you will want for the music that you will be creating. You can find a list of *Tested* plugins [here](http://lmms.io/wiki/index.php?title=Tested_VSTs), these are very useful however some do cost money. If you do not have any that you know you want then the default VSTs/Plugins work perfectly fine.
![IMAGEDefault](lmmsdefault.png)
You can use any MIDI device to play while recording to create the sound effects.

##Some buttons you will want to know
* `CTRL + E` Export
* Clicking on the name of one of the tracks opens the mixer for that.
* The Button on the top of the bar on the left side opens up the instruments panel. In here is where all the plugins will be.

##Exporting 
In order to export from LMMS hit `Ctrl + E` and save the exported file as an .ogg while it is not required it is preferred that the option "export as loop (Remove end silence)" be used to reduce the file size. Without this there will be a small amount of silence at the end of the clip that will continue to play even if no sound is actually being played.

#Adding assets to the game
##Putting them in the folder
When you create a module there will be an assets folder with a `sounds` and `music` folder. Put your assets in the corresponding folder. Make sure that they have the correct file extension. 

##Hearing it in game.
Once in the correct folder you can call them using a call like this:
`audiomanager.playSound(Assets.getSound("MagicalMusic:Tune").get());`

##Example(s)
[Command playing](https://youtu.be/C7xDOMuHOxI)

##More on LMMS
Github: https://github.com/LMMS/lmms

Site: https://lmms.io/

Documentation: https://lmms.io/documentation/
