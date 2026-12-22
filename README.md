# Dead Space 2 for Android, Windows and Linux - beta (unofficial)

A fan project. It is **not affiliated with, endorsed by or connected to Electronic Arts or Visceral Games**. Dead Space is a trademark of
Electronic Arts Inc.

**Nothing from the game is included here.** This package holds only our own code and build scripts. You build the game yourself, on your own PC,
from **your own legally owned** Xbox 360 copy. What you build contains your game: **do not share it**.

## Contents
1. [What is new compared to the original game](#1-what-is-new-compared-to-the-original-game)
2. [What you need](#2-what-you-need)
3. [Build it on Windows](#3-build-it-on-windows)
4. [Build it on Linux](#4-build-it-on-linux)
5. [Put it on your phone](#5-put-it-on-your-phone)
6. [Play on a PC, and move it to another PC](#6-play-on-a-pc-and-move-it-to-another-pc)
7. [How to play Horde](#7-how-to-play-horde)
8. [Play Horde with friends](#8-play-horde-with-friends)
9. [Run your own servers](#9-run-your-own-servers)
10. [Settings, touch controls, 60 fps](#10-settings-touch-controls-60-fps)
11. [Update to a new version](#11-update-to-a-new-version)
12. [If something goes wrong](#12-if-something-goes-wrong)
13. [Known problems, and how to report one](#13-known-problems-and-how-to-report-one)
14. [Extras: Vandal suit, other games, commands](#14-extras-vandal-suit-other-games-commands)

---

## 1. What is new compared to the original game

**The whole game**
- Runs directly on Android phones, Windows PCs and Linux PCs. It is not an emulator you have to set up.
- Story (both discs) and the Severed DLC, if you own it.
- 60 fps switch and a field-of-view slider in the game's own settings menu.
- On-screen touch buttons on Android. RUN and AIM are switches, so you do not have to hold them.
- Your saves are backed up on the phone once a day.

**Horde - a new mode**
- Endless waves of necromorphs on a multiplayer map. Alone, or co-op with up to 4 players.
- Slashers, leapers, exploders and enhanced slashers climb out of the vents and hunt you.
- Every 5th round is a special round: a hunt or a boss fight. Rounds 20, 25, 30 and so on can bring Brutes and the Ubermorph.
- Enemies get tougher from round 11. Enhanced (black) necromorphs appear from round 16.
- A store: 11 guns, ammo, six upgrades, **Pack-a-Punch** and a random **supply crate**.
- **Power-up coins** from kills: max ammo, double credits, insta-kill, nuke, medkit, stasis.
- Stasis and kinesis work. You can impale enemies with their own blades.
- Retry after death without leaving the level.

**Multiplayer**
- A server list in the game: finds games in your home network by itself, and saves your favourites.
- Phone and PC can play together.
- Your own Horde server, and an internet relay so that players do not have to open ports.
- The **original** multiplayer (humans against necromorphs) runs again with your own server instead of EA's closed ones (PC).

**The builder**
- One window with step-by-step help. The progress bar is Isaac's RIG spine: red, orange, yellow, blue.
- Windows and Linux versions, both can be built on either system. Each is one folder. Drag it to another PC and play.
- Connects to your phone step by step: install, update, save backup and restore with one click.
- App update only: one small file for the phone, no game files.
- It tells you when a new beta is out and updates itself if you say yes.
- Your original game files are only read. They are never moved, changed or deleted.

---

## 2. What you need

**Your own Xbox 360 Dead Space 2**
- Disc 1 and disc 2: as `.iso`, as zip, or unpacked (a folder with `default.xex` in it).
- Title Update 2. You do not need Title Update 1: update 2 contains it. Having both in the folder is fine.
- Optional: your DLC (Severed and so on), and the [Vandal suit mod](#vandal-suit-optional).

Put everything into **one folder**. Sub-folders and zip files are fine:
```
My DS2 files
  Dead Space 2 (Disc 1).iso
  Dead Space 2 (Disc 2).iso
  Title Update 2.zip
  Severed.zip
```

**A PC to build on**
- Windows 10/11 or Linux (64-bit). 16 GB of memory is recommended.
- Free disk space: about 70 GB on Windows, 50 GB on Linux. Most of it can be deleted afterwards.
- Internet for the first build.

**Windows version and Linux version**
There are two separate PC versions. You can build **both on the same PC**, whatever system it runs:

| Version | Runs on | Can be built on |
|---|---|---|
| Windows | Windows 10/11 PCs | Windows or Linux |
| Linux | Linux PCs, Ubuntu 24.04 or as new | Linux or Windows |
| Android app | phones | Windows or Linux |

**To play**
- Phone: 64-bit ARM, Android 12 or newer, Vulkan, about 17 GB free on the phone or its SD card.
- PC: a graphics card with a normal, up-to-date driver (Vulkan), about 20 GB free, and a **controller**.

---

## 3. Build it on Windows

1. Right-click the zip, choose **Extract All**. Use a short path such as `C:\ds2-beta-src`.
2. Open the folder and double-click **THE-ISAAC-CLARKE-COLLECTION.bat**. A page opens in your browser. It runs only on your PC.
   - "Windows protected your PC"? Click **More info**, then **Run anyway**.
   - It asks to download Python? Click **Yes**.
3. **01** - click where you want to play: Android phone, Windows PC, Linux PC, or several.
   For the phone also choose **Whole game** (first time) or **App update only**.
4. **02** - click **Dead Space 2**.
5. **04** - press **Browse** and pick the folder with your game files. Press the second **Browse** and pick the output folder: the finished game goes there.
6. Press **1 · Check my files**. Green ticks are good. A red ✖ tells you what is missing.
7. Press **2 · Build**. Small windows may ask you something. They can hide behind the browser. Click **Yes**:
   - **Windows Security**: Windows often mistakes the builder's own tools for a virus and deletes them. **Yes** stops that.
   - **Download build tools?** They go into `C:\ds2b\tools`. Only Microsoft's C++ Build Tools are really installed.
8. Wait. The first build takes **1 to 3 hours**, later ones are much faster. The spine fills from red to blue. Do not let the PC sleep.
9. "Done!" - open your output folder:

| Folder | What to do with it |
|---|---|
| `Dead-Space-2-Phone` | [part 5](#5-put-it-on-your-phone) |
| `Dead-Space-2-App-Update` | [part 11](#11-update-to-a-new-version) |
| `Dead-Space-2-Windows`, `Dead-Space-2-Linux` | [part 6](#6-play-on-a-pc-and-move-it-to-another-pc) |

If it stops, press **Build** again. It goes on where it stopped.

---

## 4. Build it on Linux

1. Unpack the zip and open a terminal in the folder.
2. Install the tools, once (made for Ubuntu 24.04, asks for your password): `bash release/setup-linux.sh`
   Then close the terminal and open a new one.
3. Start the builder: `bash the-isaac-clarke-collection.sh`. A page opens in your browser. It runs only on your PC.
4. Now do the same as on Windows: steps 3 to 9 of [part 3](#3-build-it-on-windows).

For the Windows version you are asked to accept Microsoft's license first. The builder then downloads Microsoft's C++ files (about 700 MB).

---

## 5. Put it on your phone

There are two ways. Both give the same result.

### The easy way: connect the phone
1. On the builder page go to **05 Your phone** and press **Connect my phone**. If it asks, press **Get the phone tool**.
2. Choose **USB cable** or **Wi-Fi** and follow the steps on the page. In short:
   - Phone: **Settings > About phone**, tap **Build number** 7 times. This unlocks **Developer options**.
   - USB: switch on **USB debugging**, plug in the cable, tap **Allow** on the phone.
   - Wi-Fi: switch on **Wireless debugging**, tap **Pair device with pairing code**, type the address and the 6-digit code into the page, press **Pair**.
3. Wait for the green text **✔ Connected** with the name of your phone. The buttons only appear when the connection is confirmed.
4. Press **Install app + game files (first time)**. It copies about 16 GB. Tick **game files on the SD card** if the phone is too full.
5. Open Dead Space 2 on the phone. When you see **Press START**, you are in.

When you are done you can switch USB debugging or Wireless debugging off again.

### By hand: copy it yourself
1. Open `Dead-Space-2-Phone` in your output folder. Copy `Dead-Space-2.apk` to the phone and tap it. Allow "install unknown apps" if the phone asks.
2. Open the app once, then close it. It makes its folders.
3. Connect the phone with a USB cable and choose **file transfer** on the phone.
4. On the PC, open the folder `copy-into-Android-data-...`. Copy **what is inside it** (`disc1`, `disc2`, `dlc`) to
   `Android\data\com.isaacclarkecollection.deadspace2\files\` on the phone. The same place on the SD card works too.
5. Open the app again.

If the PC does not show `Android\data`: copy the folders to the phone's Download folder, then move them with the phone's file manager.

**Keep the folder `keystore-backup`.** Every later update needs the key in it. Do not give it to anyone.

### Back up your saves, and put them back
1. Connect the phone as above, until it says **✔ Connected**.
2. Under **Your saves** press **Browse** and pick a folder on your PC.
3. Press **Back up saves to this PC**. You get a folder with the date in its name. Every save is checked after copying.

To put saves back: close the game on the phone, choose the backup in the list, press **Put these saves back on the phone**.
The saves that are on the phone now are copied to the PC first, so you can always go back. Save slots that are not in the backup stay as they are.

---

## 6. Play on a PC, and move it to another PC

**Start the game**
1. Connect a controller.
2. Open the folder `Dead-Space-2-Windows` or `Dead-Space-2-Linux`.
3. Windows version: double-click **play.bat**. Linux version: open a terminal in the folder and type `bash play.sh`.

A Windows version that was built on Linux may install Microsoft's C++ runtime at the first start. Windows asks for permission once.

**Move it to another PC**
1. Close the game.
2. Drag the **whole** folder to a USB stick, an external drive or the other PC.
3. On the other PC, start **play** in the folder. Nothing has to be installed. Your saves come along.

The Windows version runs on Windows only, the Linux version on Linux only (Ubuntu 24.04 or as new). Which PC you built it on does not matter. Avoid the sign `&` in folder names on Windows.

**What is in the folder**

| Name | What it is |
|---|---|
| `play` | story, Severed, Horde and Horde co-op |
| `play-original-online` | the original online multiplayer |
| `start-horde-server`, `start-online-server`, `start-relay` | the servers, see [part 9](#9-run-your-own-servers) |
| `settings.txt` | your player name and server name |
| `game`, `game1` | copies of your game files |
| `saves` | your saves. Copy this folder to back them up |
| `settings` | game settings, server list, `horde.ini` |
| `logs` | small error logs for reports |
| `app` | the program. An update replaces it |

**Your original files stay where they are.** The builder only reads them and puts copies into this folder.
Once the game runs, you can delete the builder's work folder (`C:\ds2b` or `~/ds2-build`) to get the space back. Keep it if you want fast updates.

---

## 7. How to play Horde

1. In the main menu choose **multiplayer**, then **horde** (the last row).
2. A server list opens. Choose **Play Solo** to play alone.
3. Survive the waves. Between waves you have 20 seconds: buy guns, ammo and upgrades at the store with your credits.
4. Walk over glowing coins to take power-ups.
5. If you die, press **A** to start again from wave 1.
6. To leave: pause, **quit**, **yes**. On the phone the app restarts itself to the title screen (about 30 seconds). That is normal.

**In the store**
- **Pack-a-Punch**: double damage and full ammo for the gun in your hands. Once per gun.
- **Supply crate** (2000 credits): a random gun, sometimes overcharged. The Foam Finger is only in here.
- **Upgrades**: health, armor, damage, stasis recharge, stasis capacity, kinesis.
- Buying a gun you already own gives you ammo.

---

## 8. Play Horde with friends

Everyone needs the **same version** of this beta. Phones and PCs can play together. Up to 4 players.

**In the same home network**
1. One player hosts: **multiplayer** > **horde** > **Host Co-op Game**.
2. The others open **multiplayer** > **horde**. The game appears in the list by itself. Select it and press **Join Server**.
3. In the level, press **D-pad up** if the list says "not ready". The first wave starts when everyone is READY.

**The game is not in the list?** Choose **Direct Connect** and type the host's address. The host finds it at the bottom of the same screen, after
"this device". Use **Add Server** to save it for next time.

**Good to know**
- If you die and someone survives the round, you come back in the next round. The game is over when everybody is down.
- START asks everyone to vote for a pause.
- You can leave and join again: you keep your guns and credits as long as the match runs.

**Over the internet**: use the relay, [part 9C](#9c-relay-horde-over-the-internet).

---

## 9. Run your own servers

All servers are in the PC version's folder (Windows or Linux) ([part 6](#6-play-on-a-pc-and-move-it-to-another-pc)). On Windows the files end in `.bat`: double-click
them. On Linux they end in `.sh`: type `bash` and the name, for example `bash start-relay.sh`.

| I want to ... | Start |
|---|---|
| just play Horde with friends at home | nothing: one player hosts in the game, [part 8](#8-play-horde-with-friends) |
| run Horde matches on a PC that does not play itself | A: `start-horde-server` |
| play the original multiplayer again | B: `start-online-server` |
| play Horde with friends over the internet | C: `start-relay` |

**First, once:** open `settings.txt`, write a name behind `server_name =`, save.
**Firewall:** when Windows asks if the program may use the network, click **Allow** (private networks).
**Stop a server:** close its window.

### 9A. Horde server
1. On the server PC, start **start-horde-server**. It needs a graphics card like the game does. A small window opens and goes into Horde by itself.
2. The black text window shows the address of the server, for example `192.168.1.50`.
3. Every player: **multiplayer** > **horde**. The server is in the list with its name. Press **Join Server**, or use **Direct Connect** with the address.
4. The match starts when all players are READY. The server has no character of its own, so 4 people can play.

A Linux PC without a screen works too: `sudo apt install xvfb`, then start the server as usual.

### 9B. Server for the original multiplayer
This replaces EA's closed servers, so the game's own online menus work again. PC only in this beta, and tested in a home network only.
You need **at least 4 players**.
1. On one PC, start **start-online-server**. Keep the window open. This PC can play too.
2. Every player opens `settings.txt`, writes their own name behind `player_name =` and saves. Everyone needs a different name.
3. Every player starts **play-original-online**.
4. A server list opens at the start. Pick the server and press **A**. If it is not in the list, use **Direct Connect** with the server's address.
5. Press **START** at the title, then choose **multiplayer** > **quick match**. All players meet in the same lobby.

If the server is always the same, write its address behind `online_server =` in `settings.txt`. Then the game connects without asking.

### 9C. Relay: Horde over the internet
With a relay, **one** person opens **one** port and everybody else just connects.

*The person with the relay:* (read [9D](#9d-internet-play-port-forwarding-and-its-risks) first)
1. Start **start-relay**. Keep the window open.
2. In your router, forward **UDP port 30900** to this PC. (Search for your router's name and "port forwarding".)
3. Find your public address: search the web for "what is my IP". It looks like `203.0.113.7`.
4. Send your friends that address with the port, `203.0.113.7:30900`, and a room code you make up, for example `ishimura`.

*Every player, also the host:*
1. **multiplayer** > **horde** > **Relay Settings**.
2. Type the relay address **as numbers with the port**, and the room code. Everyone needs exactly the same code. Press START to save.
3. One player chooses **Host Co-op Game**.
4. The others choose **Direct Connect**, leave the address **empty** and confirm.

To play in the home network again, open **Relay Settings** and make the relay address empty.
A Horde server (9A) uses the relay too: set the Relay Settings once in the game in the same folder, then start the server.

*Without a relay* (not recommended) the host must forward UDP ports **30741 to 30745** and **30841**, and the others use Direct Connect with the host's public address.
With more than two players the relay is the better choice.

### 9D. Internet play: port forwarding and its risks
**Please read this before you open a port.** In your home network you need none of this.

*What is port forwarding?* Your router blocks everything that comes in from the internet. A forwarded port is a door you open for one PC, so that
your friends can reach the relay or server on it.

*The risks*
- **Anybody** on the internet can reach an open port, not only your friends. Programs scan the whole internet for open ports all the time.
- The servers in this package are hobby software. They have **no password and no encryption**. A bug in them could be abused to crash the program or,
  in the worst case, to attack the PC it runs on.
- Your friends see your **public address**. It shows roughly where you live, and somebody could flood your connection with data.
- The relay owner can see the game's network traffic. The room code keeps strangers out of your match, but it is not a real password.

*How to do it safely*
1. Play only with people you know. Never post your address or room code in public.
2. Use the relay: only one person opens one port (**UDP 30900**). Everybody else opens nothing.
3. Forward only the ports in the table below, only to the one PC.
4. **Delete the rule in the router when you are done playing**, and close the server window.
5. Never turn off your firewall. Never use the router's "DMZ" or "open all ports".
6. Keep Windows or Linux up to date. Do not use a PC with important files as a server that runs all day.
7. Do not host on a work, school or shared network.

*It does not work?* Some internet providers share one address between many customers, and mobile internet almost always does. Port forwarding
is not possible there. Let another player run the relay.

**Not sure? Then do not open a port.** Playing solo and in the home network needs none.

### Ports
| Server | Ports |
|---|---|
| Horde host or Horde server | UDP 30741-30745, 30841 (list in the home network: UDP 30838) |
| Original multiplayer server | TCP 42124, TCP 42130, UDP 42124 (list: UDP 30838); every player: UDP 41000 |
| Relay | UDP 30900 |

---

## 10. Settings, touch controls, 60 fps

Open **pause > settings > a/v settings** and keep pressing DOWN to reach the next pages.

| Page | What is there |
|---|---|
| 2 | **field of view** (40 = the original game) and **60 fps** |
| 3 (Android) | **touch controls** on/off, **touch button size** |

- Shortcuts: **BACK + X** switches 30/60 fps, **BACK + D-pad up/down** changes the field of view.
- 60 fps is not steady in big fights yet.

**Touch controls (Android)**
- Without a controller the buttons appear by themselves. With a controller, or on a handheld with built-in buttons, switch **touch controls** on, then
  tap the screen.
- Walk with the left thumb. Drag anywhere on the right half to look around.
- **AIM** and **RUN** are switches: tap for on, tap again for off. **FIRE** can be held and dragged to keep aiming.

**Horde settings**: the file `horde.ini` (phone: in the app's folder, PC: in `settings`). You can change it; updates keep your version.
Delete it to get the newest default back.

---

## 11. Update to a new version

**Never uninstall the phone app to update. That deletes your saves.**

**The builder looks for updates by itself.** When it starts, it asks GitHub if there is a newer **beta release**. Work-in-progress versions are ignored.
If there is one, it shows what is new and asks you. Nothing is downloaded before you press **Update now**. The download is checked, and it goes into a
new folder next to the old one. The search sends nothing about you or your PC; switch it off with `check = no` in `release/version.txt`.

### Update the phone app
1. In the builder press **Update now**, then **Start the new version**. (Or download and unpack the new package yourself.)
2. **01**: click **Android phone**, then **App update only**. No game files are copied.
3. Press **2 · Build**. Your folders are filled in already.
4. Open `Dead-Space-2-App-Update` in the output folder. Copy `Dead-Space-2.apk` to the phone, tap it, press **Update**. Like any other Android app.
   Or connect the phone (05) and press **Update the app**. That also backs up your saves first.

Your saves and the game files on the phone stay.

### Update a PC version
Close the game and the servers. Build again with the same output folder. Your saves and settings stay.

### Good to know
- An update must be made with the same key as the first app. On the same PC this works by itself. **New PC?** Copy your old `Dead-Space-2-Phone` folder into
  the output folder of the new PC before you build. The builder takes the key from its `keystore-backup`.
- The phone app also copies your saves to `Documents/DS2-saves` once a day. That copy survives an uninstall.
- When you play with friends, everyone has to update.

---

## 12. If something goes wrong

| You see | Do this |
|---|---|
| The build stops | Read the last lines. Start it again, it continues. Still stuck: see part 13 |
| "Disc 1 was not found" | Your folder needs the `.iso`, the zip or the unpacked disc. Games on Demand copies do not work |
| "No title update was found" | Put Title Update 2 (zip or folder) into the same folder |
| "DIFFERENT version" | Your copy is another release. It may crash. You can still try, nothing gets damaged |
| "the shader translator is missing" | Windows Security deleted it. Add `C:\ds2b` to its exclusions and start again |
| "Visual Studio ... not found" | Restart Windows, start the builder again |
| "not enough free space" | Free some space or choose another drive, start again |
| "App not installed" when updating | The old app was built on another PC, with another key. Do not uninstall it. Build on the first PC, or see part 11, "New PC?" |
| Pairing does not work | The code and the port change every time. Keep the pairing window open on the phone while you type. Same Wi-Fi? |
| Paired, but not connected | Type the address from the **top** of the Wireless debugging screen. Its port is a different one |
| The phone is not found over USB | Tap **Allow** on the phone. Try another cable, some can only charge |
| The phone app shows a setup screen | It lists what is missing. Copy those folders again, part 5 |
| Black screen at the start | Wait 30 seconds, then press START |
| Slow or stuttering the first time | Normal. The game prepares its graphics once per area |
| The PC game closes at once | Update the graphics driver |
| "This Linux is older ..." | Build on that PC, or update its Linux |
| Friends do not see my game | Same version? Same network? Allow it in the firewall. Then try Direct Connect |
| Relay does not work | Address as numbers with `:30900`? Same room code? UDP (not TCP) port 30900 forwarded? |

---

## 13. Known problems, and how to report one

- First visit to an area can stutter. The sound can pop in some places.
- Tested on one phone type (Retroid Pocket 5) and on Linux. **The Windows version is new and has had little testing.** The Linux version built
  on a Windows PC is new as well.
- Internet play has had little testing.

**Report a problem:** tell us what you did, what you saw, and your phone or graphics card. Add these files. They hold no game data and no saves.
- Phone: `ds2.log`, `last-run.txt` and `driver-status.txt` from `Android\data\com.isaacclarkecollection.deadspace2\files\`.
- PC: the folder `logs`.
- Builder: `build-on-windows.log` (next to the .bat) and the folder `logs` in the work folder.

---

## 14. Extras: Vandal suit, other games, commands

### Vandal suit (optional)
A fan-made mod for the PC game. It adds the suit to the **store in the story**. Isaac keeps his normal suit until you pick it there.
The suit is not in Horde. We do not share the mod: download it yourself (free account) from
https://www.nexusmods.com/deadspace2/mods/169 and put **VandalLvl3.str**, or its zip, into your game folder before you build.

### The other games (Android)
Same builder. Pick one game at a time.

| Game | State | You need |
|---|---|---|
| Dead Space | experimental, frame rate still too low | Xbox 360 disc, USA/Asia |
| Dead Space 3 | experimental, expect crashes | discs 1 and 2 (USA) and the title updates |
| Dead Space Ignition | experimental | the Xbox Live Arcade package. After the first start press **Finish shaders** |

- Dead Space: **Options > Game Options** has 60 FPS, DS2 Controls and Field of View.
- Dead Space 3: **settings > a/v settings**, second page, has field of view and 60 fps.

### Commands instead of the window (Linux)
```
B=release/build-from-your-game.sh
bash $B check "My DS2 files"                              # are these the right files?
bash $B build "My DS2 files" "" "" ~/ds2-build            # phone app
bash $B linux   "My DS2 files" "" "" ~/ds2-build          # Linux version (DS2_PC_BASE=folder chooses where it goes)
bash $B windows "My DS2 files" "" "" ~/ds2-build          # Windows version
bash $B apk   "My DS2 files" "" "" ~/ds2-build            # only the app file, for an update
python3 release/phone.py                                  # phone commands: pair, connect, install, update, backup, restore
bash $B vandal  ~/ds2-build [path/to/VandalLvl3.str]      # add the Vandal suit later
```
Put `GAME=ds1`, `GAME=ds3` or `GAME=dsi` in front for the other games.
