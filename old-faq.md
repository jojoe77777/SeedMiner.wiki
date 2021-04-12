# SeedMiner is not allowed currently under RSG leaderboard rules




















### What is SeedMiner?
SeedMiner is a program that automatically resets Minecraft worlds, until you spawn in a biome you have selected.
### Is it allowed for speedrunning?
Yes. It does not read from any disallowed world files, and it has been approved by moderators.
### How does it detect biomes?
It reads from the advancements file to get the biome you are currently standing in. If you are in a forest, it will check the colours on the screen to look for ocean, since many island spawns are forest biomes.
### Why should I use borderless minecraft?
* You can tab out of the game without it disappearing and not recording
* You can use the hotkey to resize it to stretched for planar fog
* SeedMiner can detect forest island spawns (reading from screen does not work in fullscreen)
* SeedMiner can accurately time the delay on the world creation screen
* SeedMiner can automatically pause the game when you get a good spawn (if F3+P is enabled in-game)
### How can I use borderless minecraft?
You can download the program (not a mod) ["Borderless Minecraft" here.](https://github.com/ThatFlashCat/BorderlessMinecraft/releases/tag/v1.2.2)
If you don't want to download that, or you want a hotkey to toggle borderless, use SeedMiner's built-in borderless hotkey.
### How can I use the reset hotkey/macro without automatically resetting bad worlds?
Set up the program, then disable auto resetting by pressing the "Toggle Resetter" hotkey. 
You can still use the reset hotkey and borderless hotkey.

![](https://i.imgur.com/SVmZ8Zv.png)

### How do I install it?
1. Download the [latest version](https://github.com/jojoe77777/SeedMiner/releases/latest/download/SeedMiner.exe)
2. Run SeedMiner.exe
3. If Windows shows a warning, click "More info" then "Run anyway" (this is normal, it's not a virus)
4. Set your saves folder

![](https://i.imgur.com/kjhprJQ.png)

5. Change "Recording FPS" to the FPS that you record at in OBS/etc

![](https://i.imgur.com/Jm1YIMM.png)

6. If you use windowed or borderless (see above for why you should), enable "I use windowed/borderless"

![](https://i.imgur.com/AXrhZOt.png)

7. Set your hotkeys. Type in the name of the hotkey, from the [list of valid hotkeys here](https://github.com/btsdev/global_hotkeys#list-of-the-available-keys), then restart SeedMiner

![](https://i.imgur.com/F9RxXuW.png)

8. Open Minecraft, then press your reset hotkey. SeedMiner will create a new world, and reset it if the biome is bad.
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