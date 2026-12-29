# Pangea Zombie Survival

An open-ended zombie survival sandbox for Windows. Dig anywhere, build a base, find and fix up cars, grow food, trade, and stay alive. Play alone or with up to 8 people.

![City street](pictures/city.jpg)

## Download

You need about 9 GB of free space while installing, and 5 GB afterwards.

**The easy way**

1. Get **[Download-Pangea.bat](https://github.com/gosalosey/PangeaZombieSurvival/releases/latest/download/Download-Pangea.bat)** and put it in the folder where you want the game.
2. Double-click it. It downloads the game (about 2.8 GB), checks it and unpacks it.
3. Open the folder `Pangea Zombie Survival` and start `Pangea Zombie Survival.exe`.

**By hand**

GitHub does not take files over 2 GB, so the game comes in parts. Download every `PangeaZombieSurvival.zip.00…` file from the [latest release](https://github.com/gosalosey/PangeaZombieSurvival/releases/latest) into one folder, then open the one ending in `.001` with [7-Zip](https://www.7-zip.org) and extract it.

Windows may say "Windows protected your PC", because the game is not signed by a company. Choose **More info**, then **Run anyway**.

**You need:** Windows 10 or 11 (64-bit) and a graphics card. If it runs slowly, choose a lower quality under Options, Graphics. If you have a strong card, try Ultra.

## Play together

There is no separate server program yet. One person hosts from inside the game, and the world is saved on their computer. Up to 8 people can play, the host included. Everybody needs the same version.

- **Host:** start menu, Multiplayer, Host a world.
- **Join in the same house:** Multiplayer, Join a friend. Open games show up by themselves.
- **Join over the internet:** the host sets "Who can join" to "Also over the internet" and chooses a password. The Esc menu then shows the address to give to friends.
- **If friends cannot get in:** forward port 28420 (TCP and UDP) to the host's computer in the router, or have everybody use the same private network program, such as Tailscale, ZeroTier or Radmin VPN.

**Admin mode:** the first start makes a file called `admin-password.txt` beside the game. Write a password on its last line, then press F1 in the game and type it. Keep that file to yourself.

## What is in it

- An endless world you can dig into, with cities, towns, farms, sewers, army bases, weather and seasons
- Building in wood and stone, doors, traps, electricity, wells and farming
- Cars, trucks, motorcycles and bicycles to repair, armour and lock
- Six metals to mine, and a travelling blacksmith who makes tools and armor
- Survivor camps with quests, people who move in with you, and traders who deal in bottle caps
- Hordes every 7th night

| | |
|---|---|
| ![Woods](pictures/woods.jpg) | ![Trader](pictures/trader.jpg) |
| ![Blacksmith](pictures/blacksmith.jpg) | ![Mining with the miner's hat](pictures/mining.jpg) |

The controls are in `README.txt` in the game folder. The Guide in the game (Tab, then Guide) explains the rest.

## Credits

The game uses models, sounds and surfaces by many people. They are listed in [CREDITS.md](CREDITS.md).

The Unity project itself is not here, because some of the animations in it may only be shared inside the finished game.
