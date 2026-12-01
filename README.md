# Helix Monster Play

Ever wanted to be the monster for once? This is a mod for **Helix: Feed The World** where you play the monster and Helix has to deal with you for a change. 18+ only, and still very WIP.

Full intro with screenshots: https://mewsername.github.io/HelixMonsterPlay/

![Playing as Ezmir](https://mewsername.github.io/HelixMonsterPlay/shots/ezmir.jpg)

## What it does

- **Play as the monster:** you vs an AI Helix that circles you, dodges, learns your attacks, and gets scared or friendly depending on how you treat it.
- **Play online:** grab a friend. One of you is Helix, the other is the monster, each on your own PC. There's a lobby, chat, and you can join through Steam or with a short code.

Works with Wolfo, Ezmir, Yama, Gridiron, Meilu, Sholstim and Liala. Made for game version 0.7.2.

## Install

1. [Download the mod](https://github.com/Mewsername/HelixMonsterPlay/releases/latest/download/HelixMonsterPlay.zip).
2. Unzip it into your game folder (the one with `HelixFTW.exe`). The game's 0.7.2 download doesn't include BepInEx anymore, so the mod brings it along.
3. Start the game and click past the 18+ notice and the title screen. You'll see **Mode** and **Play online** in the main menu.

Want it gone? Just delete `BepInEx\plugins\HelixMonsterPlay`.

### Linux

The Linux version of the game doesn't come with BepInEx, so there's a separate download that has it.

1. [Download the Linux version](https://github.com/Mewsername/HelixMonsterPlay/releases/latest/download/HelixMonsterPlay_Linux.zip).
2. Unzip it into your game folder (the one with `HelixFTW.x86_64`). If you already put BepInEx in there yourself, let it overwrite.
3. Start the game with `./run_bepinex.sh` from that folder instead of `HelixFTW.x86_64`. If you added the game to Steam as a non-Steam game, set its launch options to `./run_bepinex.sh %command%`.

If the mod doesn't show up, run `chmod +x run_bepinex.sh` once, and send me `BepInEx/LogOutput.log`.

Running the Windows version through Proton or Wine works too: use the normal download and set `WINEDLLOVERRIDES="winhttp=n,b"` (as a Steam launch option: `WINEDLLOVERRIDES="winhttp=n,b" %command%`).

There's also **Helix Mod Manager** (`HelixModManager.exe`, on the releases page): a small app to play, switch mods on and off, install or update mods by dropping their zip on it, and change their settings without digging through files. It works for any BepInEx mod, not just this one. It's Windows only. If your game doesn't have BepInEx (0.7.2 doesn't come with it anymore), it installs it along with the mod. That needs Mod Manager 1.2.0 or newer, so grab the new one from the releases page.

## Controls

| Key | What it does |
|---|---|
| WASD / left stick | Move |
| Mouse / right stick | Camera |
| Shift / hold B | Sprint |
| Left click / RB | Attack |
| Right click / RT | Grab |
| Shift + click | Sprint attacks |
| R / Y | Special move |
| Space | Dodge (if your monster has one) |
| Tab | Full move list, then 1-9 and 0 to use any move from it |
| F6 | Switch mode (monster, just watching, normal Helix) |
| F7 | Change Helix's personality |
| F8 | Hide the HUD |

**Helix in your belly:** hold left click to fill the belly action arrow, right click for the wait arrow. R spits Helix back out.

**Pushing back:** tap W/A/S/D toward an arrow that takes Helix deeper (or finishes) to fill it, like Helix does with its arrows. Each tap also drags back the escape arrow Helix is pushing, and each of Helix's struggles drags yours back, so it's a tug of war. Hold Shift to push the please arrows instead.

**Carrying Helix:** some monsters carry Helix somewhere, like Yama taking it to her den. You do the walking. A purple light marks the spot, just stand on it.

**Liala's pool:** Liala starts in her pool and stays there until you move, which gets her out. While she's in the pool, **1** grabs Helix when it's right next to you and **2** drinks the wine, but only once Helix has brought it to you. With the wine in hand you can take a sip or put it down. Holding Helix in the pool you can swallow it, and in your belly you can rise up for some more wine (again only if Helix brought some). **R** always lets Helix go. **Go to your pool** in the move list walks you back, and after winning she goes back on her own.

**Sholstim lying down:** pick **Lie down** from the move list and he curls up. While he lies there, **1** rolls him over for belly rubs and **2** opens his maw, and Helix gets his usual reactions when it pets him. When Helix rubs his belly you can wiggle happily, pull Helix into a cuddle, gobble it up or let it go (R), depending on his mood. WASD always gets him back up, with his own stand-up animation.

## The AI Helix

- It watches your attacks (where they hit and when) and learns to get out of their way: a step back when that's enough, a roll to where the hit won't land when it isn't, and never into a wall or off a ledge.
- It tries different ways to get at you, like rushing in, circling to your back, baiting a swing or taking a run-up, and sticks with what works against you.
- Its mood changes with the fight: scared, angry, cocky, exhausted, fond and more. The HUD shows it next to its personality, and it changes how Helix fights and struggles.
- Inside you it paces itself: if struggling on a tired bar gets it nowhere, it waits for a full stamina bar and then goes all out, and remembers which monsters need that.
- It remembers you. What it learned about each monster and how you treated it carries over to the next fight: gentle fights build trust, biting it while it pets you makes it hold a grudge. Delete `BepInEx\config\HelixMonsterPlay.helixmemory.txt` to make Helix forget everything.

## Playing online

1. You both need the same version of the mod. Hit **Play online** in the main menu.
2. Pick how to connect:
   - **Steam** (easiest, you both need Steam open): the host picks **Host** and who they want to play, then invites their friend from the lobby. The invite pops up in the friend's game (they need it open with the mod); they click **Join**, or go to **Steam > Join**.
   - **Join code** (no Steam): the host picks **Host** and the mod opens the port on their router by itself. The lobby shows a code with a **Copy** button. The friend goes to **Join code > Join** and pastes it.
3. In the lobby you can chat, the host picks the stage and can swap roles. The friend hits **Ready**, the host hits **Start**.
4. During the fight, Enter opens the chat. Whatever the monster player types also shows up in the game's dialogue box, as if the monster were talking (with its portrait for Sholstim, Meilu and Gridiron). When the host goes back to the menu, you both end up in the lobby again.

Good to know:

- Windows and Linux players can play together, through Steam or with a join code.
- Steam will say you're playing "Spacewar" while the game is open. That's normal, the mod borrows Valve's free test app for Steam online play. Invites come from inside the game, not from Steam's chat. You can turn Steam off with `UseSteam = false` in the config.
- Code not working? Some routers don't allow opening ports automatically, and some internet providers share one address between lots of people. The lobby tells you if that happens. Use Steam instead, or a Tailscale / ZeroTier / Hamachi network. Windows might also ask to let the game through the firewall the first time you host, just allow it.
- It's one friend at a time, and the connection isn't encrypted, so only play with people you know.
- When the host starts a fight, their game waits until you've finished loading, so nobody gets a head start.
- Pausing pauses the game for both of you, and the pause screen says who paused it. Either of you can resume.
- Went back to the menu by accident? Hit **Rejoin the fight** in the lobby.
- If your friend leaves or their connection drops, your lobby stays open so they can join again. Meanwhile the AI takes over their character.
- Lock-on doesn't work for a friend playing Helix.
- Whoever plays Helix sees the monster's dialogue and their own pet/attack mode, and Sholstim's lying moves and belly rubs work whichever of you hosts.

## Settings

The config file `BepInEx\config\com.monsterplay.helixftw.cfg` shows up after the first start:

- `StartMode`: what mode you start in (MonsterPlay, Spectate or Vanilla)
- `Personality`: Helix's personality (Brave, Friendly, Timid, Submissive or Mixed)
- `DodgeSkill`: how good Helix is at reading and dodging your attacks, 0 to 1
- `AttackRate`: how eager Helix is to go in
- `ShowThoughts`: show what Helix is thinking on the HUD
- `WalkSpeedMultiplier`: makes the monster walk faster than its slow stalk
- `CameraDistanceMultiplier`: how far the camera sits from the monster
- `SwapVictoryText`: Victory / Game Over from the monster's point of view
- `Online`: your name, the port, whether to use Steam, and `MonsterChatInDialogueBox` to show the monster player's chat in the dialogue box

## Known issues

- A few moves only work in the situation they were made for, so things like counter attacks aren't in the move list.
- Lock-on is off while you play a monster.
- Ezmir's burrow digs toward Helix by itself and comes back up within about 10 seconds.
- There will be bugs, especially online. If something breaks, open an issue or send me `BepInEx\LogOutput.log` and tell me what you were doing when it happened.

## Credits

Helix: Feed The World is made by Serkular, Alsnapz and Crebalt. No game files are included here, and please don't sell or reupload the game.

Uses BepInEx and HarmonyX (the Linux download includes BepInEx, LGPL-2.1). The Steam stuff uses [Steamworks.NET](https://github.com/rlabrecque/Steamworks.NET) (MIT, license included) and Valve's steam_api64.dll / libsteam_api.so.
