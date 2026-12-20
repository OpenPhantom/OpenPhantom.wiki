# Multiplayer Guide

OpenPhantom 2.0.0 adds co-op for up to four players. You play through the campaign together: one
player hosts, and the others join the host's game with heroes of their own.

## Before you start

* Every player needs the **same OpenPhantom release**, installed with **Full installation,
  everything**. The multiplayer is part of it.
  [Download the latest release](https://github.com/OpenPhantom/OpenPhantom/releases/latest).
* The latest release is the Christmas Beta. It can't join a game on the normal 2.0.1, or the other way
  round, so update together. We haven't tested co-op on the beta yet. If something goes wrong,
  please [tell us](Issues).
* Don't add other DLLs to the `mods` folder. A session only accepts this release's own files, and
  the lobby names the file if something doesn't match.
* If you upgraded, let the installer lay down the new `engine_fixes.ini`. Only the shipped file
  switches the multiplayer on.

## Open the multiplayer menu

Start the game and wait for the main menu, then press **M**.

<img width="900" alt="Star Wars  Episode 1 The Phantom Menace Screenshot 2026 10 02 - 12 31 11 28" src="https://github.com/user-attachments/assets/c23feb53-12ff-41a8-843d-1a296895771c" />

### Set your player name

Click **PLAYER NAME** and type a name before you host or join, so the others know who you are. It
can be up to fifteen characters. Then click **Apply** and go back.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/382befe7-b242-4282-b46b-60dbcd643bad" />

<img width="900" alt="image" src="https://github.com/user-attachments/assets/1c3da669-cdcf-41b9-b96e-2bc25fe1afa1" />


### Choose the network

At the top of the page there is a button that says **NETWORK: LAN**. Click it until it says
**NETWORK: PUBLIC**.

<img width="900" alt="Star Wars  Episode 1 The Phantom Menace Screenshot 2026 10 02 - 12 31 17 87" src="https://github.com/user-attachments/assets/6cfd0219-cb49-485d-9e08-fa9ce2408e84" />

<img width="900" alt="Star Wars  Episode 1 The Phantom Menace Screenshot 2026 10 02 - 12 31 22 29" src="https://github.com/user-attachments/assets/4541fd90-0096-444b-8891-b2c01e78e81b" />

* **NETWORK: PUBLIC** is for playing over the internet. Use it to host or to join an online game.
* **NETWORK: LAN** is only for players on the same home network.

The host and everyone joining must be on the same setting.

## Online play is simple and safe

Online games go through the OpenPhantom relay, a server we run that is always on. You can host a
game whenever you like. You don't need port forwarding, a VPN or any other program.

Your game only ever connects to the relay, never straight to another player. The other players
never see your IP address and you never see theirs, and the connection to the relay is encrypted.
The website's [legal page](https://swopenphantom.org/legal.html#relay) describes what the relay
handles.

## Hosting a game

1. Press **M**, set your name and switch to **NETWORK: PUBLIC**.
2. Click **HOST A GAME**.
3. Give the session a name, a password if you want one (leave it empty for none), and the number of
   seats, two to four including you.
4. Tick **Public list** if you want anyone to find the game in the list. Leave it off and only the
   people you give the code to can join.
5. Click **ON TO THE LOBBY**. The lobby shows the session code, for example `Code: ABCD-EFGH`. Send
   it to your friends.
6. In the lobby, pick **Choose a map** or **Choose a saved game**, and set **Friendly fire**.
7. When everyone is ready, click **START THE GAME**. The line under the player list says who isn't
   ready yet.

With a saved game, every player is sent your save and starts next to you.

## Joining a game

1. Press **M**, set your name and switch to **NETWORK: PUBLIC**.
2. Click **JOIN A GAME**.
3. Pick the session from the list, or type the code the host gave you.
4. Click **Join**. If the host set a password, you'll be asked for it.
5. In the lobby, pick a hero and click **I am ready**.

You can join a game that has already started the same way. The lobby says
`The session is on. Pick a hero, then READY.`, and after **I am ready** you arrive next to the host.

## In the game

* Press **T** to open the chat. **Enter** sends your message and **Escape** closes the chat. You
  stand still while you type, and the game carries on around you.
* The pause menu doesn't stop the game for the others, and you can still be hit while it's open.
* Only the host can talk to other characters. Players standing close enough hear the conversation
  and see the subtitles.
* Cutscenes play for the host only, and the others keep playing. If another player sets one off, the
  host is brought to them.
* When the level moves the host somewhere else, the other players are brought along.
* If you're killed, you come back next to a player who is still standing.
* When the host leaves, the game ends for everyone. When the other players leave, the host keeps
  playing.

## Settings: the dev menu

Press **F6**, or the key just below **Escape**, to open the dev menu. On a controller, press
**View**. The **Engine** heading on the **OpenPhantom** tab has the field of view, the draw
distance, the fog and the subtitle size.

During a session everyone plays with the host's draw distance, fog, dismemberment setting and
difficulty, and those rows show the host's value. Your own settings come back when the session
ends, and nothing in your settings file is changed. The **Multiplayer** heading has
three rows:

* **Key that opens the chat** changes the chat key.
* **Repair lock** gives you your controls and camera back if a scene is still holding them.
* **Teleport to host** puts you next to the host.

Each player turns the **Festive** parts on for themselves. If you have the snow on and a friend
doesn't, only you see it. The sleigh you can fly is for single player.

## Playing on a LAN

For players on the same network, leave the button on **NETWORK: LAN**. When hosting, tick **Show on
the LAN** so the others see the game in their list. Players can also join by typing the host's
address and port, for example `192.168.1.20:27960`, and keep it with **Remember**.

A LAN game doesn't use the relay. It uses UDP ports 27960 and 27961, and Windows may ask about its
firewall the first time you host. Allow it.

## If something goes wrong

* **Hosting blocked by** or **Refused by the host:** followed by a file name means there's a DLL in
  your `mods` folder that isn't part of this release, or one of your files differs from the host's.
  Remove the extra DLL, or reinstall the latest release.
* A custom map has to be installed on every player's PC.
* Report problems on the [Issues](Issues) page and attach `engine_fixes.log` from **every** PC that
  took part. It's next to `WMAIN.EXE`.

## Not in yet

* Four players at most, and the game ends when the host leaves.
* The chat works in levels only, not in the lobby, and only in plain text without accents.
* Team Deathmatch isn't available yet.
