### What is SeedMiner?
SeedMiner *was* a program that automatically resets Minecraft worlds, until you spawn in a biome you have selected.
Due to rule changes for speedrunning, it now only provides a macro for resetting worlds.
### Is it allowed for speedrunning?
Yes. The automatic functionality has been removed, it does not read from advancements files or F3. All resets are manually triggered by the runner.

![](https://i.imgur.com/SVmZ8Zv.png)

### How do I install it?
1. Download the [latest version](https://github.com/jojoe77777/SeedMiner/releases/latest/download/SeedMiner.zip)
2. Run SeedMiner.exe
3. If Windows shows a warning, click "More info" then "Run anyway" (this is normal, it's not a virus)
4. Set your saves folder

![](https://i.imgur.com/kjhprJQ.png)

5. Change "Recording FPS" to the FPS that you record at in OBS/etc

![](https://i.imgur.com/Jm1YIMM.png)

6. If you use windowed, enable , enable "Unfocused mode

7. Set your hotkeys. Type in the name of the hotkey, from the [list of valid hotkeys here](https://github.com/btsdev/global_hotkeys#list-of-the-available-keys), then restart SeedMiner

![](https://i.imgur.com/F9RxXuW.png)

8. Open Minecraft, then press your reset hotkey. SeedMiner will create a new world
When you are in a run and decide to reset, press the reset hotkey again.


#### Optional:

If you want to to see more in the nether, enable "Abuse Planar" and use the toggle borderless hotkey. This will stretch your game like this:

![](https://i.imgur.com/kniOCbH.png)

This can be used to find fortresses post-bastion. If you want your game to squish in OBS, right click on your game capture, and Transform -> Stretch to Screen.

![](https://i.imgur.com/9OufFIb.png)


## Why does SeedMiner not run?
If SeedMiner crashes when you try to run it, try deleting C:\Users\XXX\.mcResetSettings.json

## Why does the reset hotkey not work?
Make sure that you have the correct saves path set in SeedMiner