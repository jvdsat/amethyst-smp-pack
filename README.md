# Amethyst SMP Modlist
This project contains the setup instructions and modlist install for the Amethyst SMP.

This server is meant to be pretty chill. There's keep inventory and many powerful items making gearing up easier. I also plan to run this server at least until Dec 2028 so no rush.

The server IP is: 
```
mc.jvdsat.net
```
<br> The world map is at:
```
https://map.jvdsat.net
```
Minimum Specs
- Modern Intel i5 or AMD Ryzen 5 Laptop
- Integrated Graphics (e.g. Iris Xe Graphics)

RAM ALLOCATION
8 GB Laptops: 
- Set 3072 MB RAM
- Keep render distance at 6 chunks
- Close browser and other unneeded apps. Discord might work but I can't test it.

16 GB Laptops/Desktops: 
- Set 4096 MB RAM as default
- Increase to 5120 MB RAM with shaders.

My laptop 
- 6 chunk render distance, 60 fps. No shaders, no distant horizons. Smooth gameplay, can fly with trident & Elytra.
- Intel 13th Gen i5-1335U (laptop)
- Iris Xe Graphics
- 16 GB RAM total. I assign 4096 MB RAM to the Minecraft instance

# SETUP GUIDE
### 1. Whitelist yourself on this [Google Form](https://docs.google.com/forms/d/e/1FAIpQLSdoCBcKFSYoIytfGUFq6z5je2Ee2NhS0q0q0RN6ZmQhWYP8Tg/viewform?usp=sharing&ouid=100027547836001925957)
### 2. I highly recommend [PrismLauncher](https://prismlauncher.org/), it's what I use and I can best support you. You can also use whatever launcher you have, you might have to manually sync your mods every once in awhile. If you want automatic mod sync you should use a launcher that supports pre-launch commands. MultiMC, ATLauncher, Hello Minecraft, and Modrinth supposedly support pre-launch commands but I haven't tried them.
### 3. Create a Minecraft 1.21.1 instance with NeoForge 21.1.256 modloader. Read above for the RAM allocation.
### 4. Launch the instance, then close Minecraft
### 5. Download the packwiz installer bootstrap jar at https://github.com/packwiz/packwiz-installer-bootstrap/releases/tag/v0.0.3 

### 6. If your minecraft folder has a "mods" folder, place the "packwiz-installer-bootstrap.jar" file next to it: (NOT inside the mods folder)
Example: ...\instances\1.21.1\minecraft
  - cache
  - config
  - coremods
  - debug
  - downloads
  - logs
  - **mods**
  - **packwiz-installer-bootstrap.jar**
  - resourcepacks
  - saves
  - icon.png
  - options.txt
  - servers.dat
  - etc...

### From here, go to the section depending on your install

### Option 1: For MultiMC, PrismLauncher, and ATLauncher:
Use this command as a pre-launch command:
```java
"$INST_JAVA" -jar "$INST_MC_DIR/packwiz-installer-bootstrap.jar" -s client https://raw.githubusercontent.com/jvdsat/amethyst-smp-pack/main/packwiz/pack.toml
```

For PrismLauncher, you'll need to click on the icon for the instance, then got to "Edit > Settings (left sidebar) > Custom Commands. Check "Override Global Settings", then paste the above pre-launch command into the command box.

### Option 2: For other launchers with a mods folder, manually sync:
1. Place the packwiz-installer-bootstrap.jar file to update the mods in the 'mods' folder:
2. Open a terminal in the minecraft folder (right click > Open in Terminal)
3. Run the manual packwiz command:

#### Manual Packwiz Command:
```java
java -jar packwiz-installer-bootstrap.jar -s client https://raw.githubusercontent.com/jvdsat/amethyst-smp-pack/main/packwiz/pack.toml
```

### Option 3: Last option: Download mods to a separate folder:
If your launcher has a more complex folder structure, you can download the mods inside an empty folder.
1. Create an empty folder anywhere (suggestion: create one in Downloads)
2. Place the packwiz-installer-bootstrap.jar into this folder
3. Open a terminal
4. Run the manual packwiz command above
5. The program will create a "mods" folder and other packwiz related files. Open the "mods" folder and copy the mod files into your Minecraft mods folder.
  - ...\Downloads\amethyst-smp-pack
    - mods
    - packwiz-installer.jar
    - packwiz.json
    - packwiz-installer-bootstrap.jar

### 7. RECOMMENDED OPTIONS
1. After you launch the game once, close the game.
2. Download the 'options.txt' in this project, and overwrite the existing 'options.txt' in the main minecraft folder (next to packwiz-installer-bootstrap.jar). The 'options.txt' in this project has recommended keybinds, volume, settings, etc. and clears out many of the overlapping keybinds.

### 7b. OPTIONAL CLIENT SIDE MODS
- Fullbright https://modrinth.com/mod/fullbright-forge
- 3D Skin Layers

### 8. Finish
- You should be ready to go. Launch your instance.
- A BetterX window will appear on launch. Select anything you want and click Proceed.

### 9. In game options
Disable purple arrows on inventory slots & disable warning message when tools are about to break:
1. Open Inventory
2. Click triple line in top left (inventory profiles next general config menu) 
3. Click Auto refill
4. Change "show icons on enabled slots" to false
5. Scroll down to "Notifications". Change all alerts to 'false'

Sitting Mod:
- Sit anywhere: Look straight down, double press shift, then use item (right click)
- Sit on stair or slab: Look down on top of it and use item (right click)

Revive Pets:
- Craft a 'Pet Altar', and sacrifice a diamond to revive the pet
- Works for cats, dogs, horses, and parrots dying to spells, fire, lava, and void damage

Configure Keybinds:
- Options... > Controls... > Keyboard

# Player Guide

Once on the server, you should be aware of the following:

MKT Essentials
- Once you have a small base, create a 'home' with /sethome that you can teleport back to
- Use /rtp to teleport to a random location on the map
- Invite people to teleport to you with /tphere
- Request to teleport to someone with /tpa

Claims - Claim chunks as your own to prevent player and creeper griefing
1. Open Xaero's minimap with 'M'
2. Right click a chunk (or right click and drag)
3. Click 'Claim Selected'

Exploring
- Make use of explorer's compass and nature compass to find structures and biomes easier
- Use the compass (right click)

World Map
- Click on the rightmost side of the website to show the dimension and playerlist. Click on a player to see where they are.

EMI (item display)
In the bottom search bar, you can use @ to filter for a mod, or # for item tags to search for items:
- @irons
- @l_ender
- #minecraft:trim_materials
- #armors/helmets

<br>

# BACKGROUND
The modlist is meant to be updated and changed. It may also include mods whose creators do not allow them to be included in a modpack. Thus, no modpack hosted on modrinth or curseforge is provided. Such a modpack would become outdated quickly and would go against mod creator licenses.

This modlist utilizes "packwiz", a .jar program which updates your local modlist with this repository. The server also syncs with this repository using packwiz, keeping your Minecraft modlist and the server in sync.

Packwiz only manages mods to sync with the server. Your personal mods and other files will not be deleted and/or edited.

The following Minecraft launchers are known to support pre-launch commands, and thus can call the packwiz program automatically on startup, keeping your modlist automatically updated every time you launch Minecraft.
- MultiMC
- PrismLauncher
- ATLauncher

Other launchers such as CurseForge, Modrinth, Lunar Client, and Badlion Client have not been tested to support pre-launch commands. Thus, the packwiz program cannot automatically keep your modlist updated on launch. If you prefer to use these launchers, you will need to run the java command yourself to keep your modlist updated.

Mods added to this list have some thought put into it for balance and overall gameplay experience. Where possible, well received and downloaded mods are used.

The following scanners are used to periodically check the .jar files for malware:
- VirusTotal YARA-X
- MCAntiMalware.jar
- jNeedle.jar