![Pangea Zombie Survival](pictures/banner.jpg)

<div align="center">

### The world ended. You didn't. Now dig in.

An open-ended zombie survival sandbox for Windows.<br>
Endless land, ground you can dig into anywhere, and the dead on your trail. **Alone, with up to 8 friends, or on your own server for 20.**

[![Download](https://img.shields.io/badge/DOWNLOAD_FOR_WINDOWS-d9622b?style=for-the-badge)](https://github.com/gosalosey/PangeaZombieSurvival/releases/latest/download/Download-Pangea.bat)
[![Newest version](https://img.shields.io/github/v/release/gosalosey/PangeaZombieSurvival?style=for-the-badge&label=newest%20version&color=3a3a3a)](https://github.com/gosalosey/PangeaZombieSurvival/releases/latest)

**Free to download** · [How to install](#get-the-game) · [Play with friends](#play-together) · [What's new](https://github.com/gosalosey/PangeaZombieSurvival/releases/latest)

</div>

---

You wake up with a bone knife, two cans of beans, a little water and a tent. What happens next is up to you. Search an empty city before dark. Tunnel under a hill and live there. Fix up an old camper and never sleep in the same place twice. Or build a house with pink curtains and ring it with flame turrets.

![An abandoned city street](pictures/city.jpg)

## Dig anywhere

The ground is real. Cut a cellar under your house, a trench around it, or a mine straight into the mountain. Six metals and fifteen kinds of precious stone are waiting down there. Bring a light.

| | |
|---|---|
| ![A tunnel lit by a miner's hat](pictures/mining.jpg) | ![A blacksmith at the forge](pictures/blacksmith.jpg) |
| **Mine** by the light of your helmet | **Find the travelling blacksmith**, who turns ore into tools and armor |

## Survive the nights

Thirteen kinds of zombies walk this land. Some crawl, some run, some spit, and one screams to call the others. On some nights they come for you in waves, and **nobody knows which night it will be**.

| | |
|---|---|
| ![Zombies at the windows of a fortified house](pictures/attack.jpg) | ![A lightning post hitting zombies](pictures/lightning.jpg) |
| **Board up** a house you found, or build your own | **Fight back** with turrets, traps, electric fences and lightning |

Thirteen weapons too, from a pipe shotgun to a marksman rifle, with parts to fit. Or go quietly with a bow, and pick your arrows up again.

## Make it home

More than 420 building pieces, from log cabin to modern, and hundreds of things to put inside. Paint it, wire it for power, dig a well, hang up curtains.

| | |
|---|---|
| ![Windows with curtains](pictures/windows.jpg) | ![Colorful furniture at night](pictures/furniture.jpg) |
| ![A vegetable garden](pictures/garden.jpg) | ![A campfire and tent at night](pictures/campfire.jpg) |

## Take it on the road

Repair, armor and lock cars, vans, trucks, motorcycles and bicycles. Best of all is the broken-down camper: get it running, furnish it, and take your home with you.

| | |
|---|---|
| ![The camper on the move](pictures/camper.jpg) | ![Inside the camper](pictures/camper_inside.jpg) |

## A living world

Seasons and weather, bears and wolves, farms, towns, cities, army bases and sewers. Survivor camps have work for you, and some people will move in with you. Traders deal in bottle caps.

| | |
|---|---|
| ![Woods in autumn](pictures/autumn.jpg) | ![Bears, wolves, boars and goats](pictures/animals.jpg) |
| ![A rusted ambulance in the city](pictures/ambulance.jpg) | ![A trader's outpost at night](pictures/trader.jpg) |

## Be who you want

Faces, 40 hairstyles, make-up, clothes, hats and glasses.

![Creating a survivor](pictures/character.jpg)

## Play it your way

- **As hard as you like.** Set how many zombies there are, how tough they are, how hungry you get, how much you find and how much you can carry. Change it whenever you want.
- **Just want to build?** Turn off the attacks and the wandering hordes.
- **Collect things.** 296 little treasures are hidden out there, and yes, there are rubber ducks.
- **Mouse and keyboard or an Xbox controller.**

All pictures are from the game itself. The game is still growing, and updates come often. Found a bug or have an idea? [Tell us here](https://github.com/gosalosey/PangeaZombieSurvival/issues).

---

## Get the game

You need about 10 GB of free space while installing, and 6 GB afterwards.

**The easy way**

1. Get **[Download-Pangea.bat](https://github.com/gosalosey/PangeaZombieSurvival/releases/latest/download/Download-Pangea.bat)** and put it in the folder where you want the game.
2. Double-click it. It downloads the game (about 3.5 GB), checks it and unpacks it.
3. Open the folder `Pangea Zombie Survival` and start `Pangea Zombie Survival.exe`.

**By hand**

GitHub does not take files over 2 GB, so the game comes in parts. Download every `PangeaZombieSurvival.zip.00…` file from the [latest release](https://github.com/gosalosey/PangeaZombieSurvival/releases/latest) into one folder, then open the one ending in `.001` with [7-Zip](https://www.7-zip.org) and extract it.

Windows may say "Windows protected your PC", because the game is not signed by a company. Choose **More info**, then **Run anyway**.

**You need:** Windows 10 or 11 (64-bit) and a graphics card. If it runs slowly, choose a lower quality under Options, Graphics. If you have a strong card, try Ultra or Cinematic. Mouse and keyboard or an Xbox controller.

## Play together

**From inside the game:** one person hosts, and the world is saved on their computer. Up to 8 people can play, the host included.

**On a server of your own:** start `Start-Server.bat` in the game folder. Up to 20 people can play, and nobody has to host. `SERVER.txt` beside it explains every step. To update a server, double-click `Update-Server.bat`; worlds, players and settings stay.

Everybody needs the same version. Players get the newest one with `Update-Game.bat`.

- **Host:** start menu, Multiplayer, Host a world.
- **Join in the same house:** Multiplayer, Join a friend. Open games show up by themselves.
- **Join over the internet:** the host sets "Who can join" to "Also over the internet" and chooses a password. The Esc menu then shows the address to give to friends.
- **If friends cannot get in:** forward port 27420 (TCP and UDP) to the host's computer in the router, or have everybody use the same private network program, such as Tailscale, ZeroTier or Radmin VPN.

**Admin mode:** the first start makes a file called `admin-password.txt` beside the game. Write a password on its last line, then press F1 in the game and type it. Keep that file to yourself.

The controls are in `README.txt` in the game folder. The Guide in the game (Tab, then Guide) explains the rest.

## Credits

The game uses models, sounds and surfaces by many people. They are listed in [CREDITS.md](CREDITS.md).

The Unity project itself is not here, because some of the animations in it may only be shared inside the finished game.
