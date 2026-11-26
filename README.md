# NgpCraft: make Neo Geo Pocket Color games

NgpCraft is a free set of tools to make **homebrew games for the Neo Geo Pocket Color (NGPC)** and the Neo Geo Pocket (NGP):
a no-code game maker, a C development kit (SDK), an open-source toolchain, an emulator with a full debugger, a music tracker and more.
Your game runs on real hardware with a flash cartridge, in an emulator, or as a Windows `.exe`.

Pick your path below. Every tool in the toolbox works with both.

## 🎨 Make a game without coding

**[NgpCraft Studio](https://github.com/Tixul/Ngpcraft-studio)**: a visual game maker based on GB Studio 4.3.2.
Build your game with scenes and events, and get a Neo Geo Pocket Color ROM.
Start here.

## 🛠️ Make a game in C / assembly

1. **Learn**
   - [NgpCraft Live Editor](https://github.com/Tixul/NgpCraft_live_editor): learn NGPC programming by editing and seeing the result live.
   - [NgpCraft Dev Wiki](https://github.com/Tixul/NgpCraft_dev_ref): hardware and Toshiba TLCS-900 reference.
2. **Start a project**
   - [NgpCraft Base Template](https://github.com/Tixul/NgpCraft_base_template): ready-to-build project (sound driver, saves, link cable included).
3. **Build it**
   - [NgpCraft Toolchain](https://github.com/Tixul/NgpCraft_Toolchain) 🧪 **alpha**: open-source C compiler, assembler and linker.
     No Toshiba program needed. The assembler and linker are mature; the C compiler is still experimental.
     Build with `-g` and debug your game line by line in C in the [NgpCraft Emulator](https://github.com/Tixul/Ngpcraft_emulator).
4. **Go further**
   - [NgpCraft Disasm](https://github.com/Tixul/NgpCraft_Disasm): TLCS-900/H disassembler for NGP / NGPC ROMs.
   - [Custom sound driver](https://github.com/Tixul/NGPC_sound_driver_custom): standalone version of the driver already included in the template.
   - [NgpCraft GB2NGP](https://github.com/Tixul/NgpCraft-GB2NGP): converts a Game Boy program into a Neo Geo Pocket Color one.

## 🧰 Toolbox (for everyone)

| Tool | What it does |
| --- | --- |
| [NgpCraft Emulator](https://github.com/Tixul/Ngpcraft_emulator) | Desktop emulator to test your ROMs: full debugger (down to your C source with the toolchain), link cable and online play, fan-translation tools. Also as a RetroArch core and on Android. |
| [NgpCraft Web Emulator](https://github.com/Tixul/NgpCraft_web_emulator) | Same core in the browser, to put your game on a website. |
| [NGPC Sound Creator](https://github.com/Tixul/NGPCraft-Ngpc-sound-creator) | Compose and export music and sound effects. |
| [NgpCraft Pixel](https://github.com/Tixul/Ngpcraft_pixel) | Turn images into NGPC-ready graphics. |
| [NgpCraft MCP](https://github.com/Tixul/NgpCraft_MCP) | Work with an AI assistant. No code: describe your game. Dev: build and debug your ROM. |

## 📦 Share your game

[NgpCraft Packager](https://github.com/Tixul/NgpCraft-Packager): turn your ROM into a standalone Windows game (`.exe`), no install needed.

## 🎮 Games made with NgpCraft

- [Over Rev](https://github.com/Tixul/Over_rev): arcade racing.
- [Kuroi Dokutsu](https://github.com/Tixul/kuroi_dokutsu): dungeon crawler inspired by *Cave Noire*.
- [StarGunner](https://github.com/Tixul/Stargunner): shoot 'em up.

## 🇫🇷 French translations

Fan translations of Neo Geo Pocket Color games into French. Each one is an **IPS patch** to apply to your own copy of the game
(no ROM is included), and most come with a kit to translate the game into another language.

| Game | Patch |
| --- | --- |
| Biomotor Unitron | [Unitron-patch-Fr](https://github.com/Tixul/Unitron-patch-Fr) |
| Biomotor Unitron 2 | [unitron-2-patch-FR](https://github.com/Tixul/unitron-2-patch-FR) |
| Cool Cool Jam | [Cool-cool-jam-patch-Fr](https://github.com/Tixul/Cool-cool-jam-patch-Fr) |
| Dark Arms: Beast Buster 1999 | [Dark-arms-patch-Fr](https://github.com/Tixul/Dark-arms-patch-Fr) |
| Densha de Go! 2 | [Densha-de-go-2-_-patch-Fr](https://github.com/Tixul/Densha-de-go-2-_-patch-Fr) |
| Dive Alert | [Dive-Alert-patch-Fr](https://github.com/Tixul/Dive-Alert-patch-Fr) |
| Evolution: Eternal Dungeons | [Evolution-eternal-dungeons-patch-FR](https://github.com/Tixul/Evolution-eternal-dungeons-patch-FR) |
| Faselei! | [faselei-patch-FR](https://github.com/Tixul/faselei-patch-FR) |
| Infinity Cure | [Infinity-Cure-patch-Fr](https://github.com/Tixul/Infinity-Cure-patch-Fr) |
| Mizuki Shigeru no Youkai Shashinkan | [mizuki_youkai_trad](https://github.com/Tixul/mizuki_youkai_trad) |
| Nige-Ron-Pa | [nige-ron-pa-ips-patch-fr](https://github.com/Tixul/nige-ron-pa-ips-patch-fr) |
| Ogre Battle Gaiden: Prince of Zenobia | [Densetsu-no-Ogre-Battle-Gaiden](https://github.com/Tixul/Densetsu-no-Ogre-Battle-Gaiden---Zenobia-no-Ouji--patch-trad-Fr) |
| Party Mail | [Party-mail-patch-Fr](https://github.com/Tixul/Party-mail-patch-Fr) |
| Pocket Love ~if~ | [Pocket-love-if-trad-fr](https://github.com/Tixul/Pocket-love-if-trad-fr) |
| SNK vs. Capcom: Card Fighters 2 Expand Edition | [Card Fighters Clash 2 patch](https://github.com/Tixul/SNK-Vs.-Capcom---Card-Fighters-Clash-2---Patch-Fr) |

Also: [SNK vs. Capcom: Card Fighters' Clash cheat](https://github.com/Tixul/SNK-vs.-Capcom-Card-Fighters--Clash-cheat), creates a save file with various cheats.

## 🗄️ Older versions (archived)

[NgpCraft Engine](https://github.com/Tixul/Ngpcraft_Engine) is replaced by [NgpCraft Studio](https://github.com/Tixul/Ngpcraft-studio).
