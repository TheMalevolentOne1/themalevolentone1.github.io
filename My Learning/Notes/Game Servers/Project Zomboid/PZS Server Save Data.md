---
tags:
  - Project-Zomboid
  - Settings
---
[[Project Zomboid]]
[[PZS Configuration Details]]

---

>[!info] Source
>These notes are made from the [PZ Server Wiki Administration](https://pzwiki.net/wiki/Dedicated_server#:~:text=server%20administrators)

---
# Save Data Location
By default the server attempts to gather game settings and world data from the folder named `servertest` inside `C:\Users\Username\Zomboid`. However, if this data does not eixst then the server generates default game settings.

The same files as previously discussed in [[PZS Configuration Details]] are also included here.

---
# Customising Server Settings
Can either be done in-game through the game client, or manually through any text editor.
## In-Game
1) Open Game.
2) Host Menu.
3) Manage Settings.
### If Previous Run Before
1) Select `servertest` from list of saved server settings.
2) `Edit Settings`.
3) Save.
### If Never Run Before
1) Click `Create New Settings`
2) Edit settings.
3) Name these settings `servertest`
4) Save.

>[info]
>The server will successfully start with the defined `servertest.ini` and lua files provided. Furthermore these settings can be verified using the *Admin* Command `showoptions` or manually opening the files in the server folder.

---
# Finding the ServerTest Folder
## Windows
To change the server name to something else than `seervertest`. 

>[!warning] **if anyone has joined the server before**
> Look for a file inside `C:\Users\Username\Zomboid\Saves`.
> 
> Name should be familiar to `123.45.0.12 _ 16261 _ a589371111b0ccerf81acc30e918f8c9` (spaces to make easier to read see).
> 
> They should **edit** the folder name.
## Linux
to change the name from `servertest` default is `~/Zomboid` or `/home/pzuser/Zomboid`. Same as above.

---
# Customising ServerTest Name (Optional)
Inside of the server files you should see three files called:
- `StartServer32`
- `StartServer64`
- `StartServer64_nosteam`

> These were previously discussed in:
> Running the Server - [[PZS Setup]]

Make a copy of whichever one you used to launch `servertest`, then rename the backup file of the old settings.

Open the original StartServer file and change the value `-servername SERVERNAME` which is directly after `-cp %PZ_CLASSPATH% zombie.network.GameServer`
### Example StartServer called Pizza
1) @setlocal enableextensions
2) @cd /d "%~dp0"
3) ".\jre64\bin\java.exe" -Djava.awt.headless=true -Dzomboid.steam=1 -Dzomboid.znetlog=1 -XX:+UseZGC -XX:-CreateCoredumpOnCrash -XX:-OmitStackTraceInFastThrow -Xms4g -Xmx4g -Djava.library.path=natives/;natives/win64/;. -cp %PZ_CLASSPATH% zombie.network.GameServer `**-servername pizza**` -statistic 0
4) PAUSE

>[!note] Numbers are representing Line and **SHOULD NOT** be used.
## Previous Setting Server Settings
If you already have some server settings that you want to utilise you must use the same name as the file located at `\Zomboid\db`.

---
[[PZS Admin Commands]]