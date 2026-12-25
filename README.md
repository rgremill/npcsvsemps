# NPCs vs. EMPs

A fixed shooter for the Atari 2600, in 8K. Wake people up from their phones, then don't shoot the ones you woke.

![NPCs vs. EMPs title screen](images/npcsvsemps-title.png)

## The game

- Ranks of gray people, all staring at their phones, march down the screen toward your defense line.
- Fire EMPs from the launcher at the bottom. Each hit wakes one person. Only one EMP can be in the air at a time.
- From wave 2, waking a whole group can turn its last person green. The Awake run for your side of the line, weaving through your aim on the way. Shooting one costs a life. Let one get across and you score a point.
- Runners, with orange phones, sprint sideways.
- The Super NPC, with a red phone, pulls new phone users into the ranks beside it. The first hit breaks the spell, and a second wakes it and its crowd.
- A Super EMP wakes every phone user on the screen. You start with one and can store five. Catch a falling lightning bolt to earn another, or shoot it to set it off.
- In waves 4 and 8, a Signal Surge sends down a wall of purple phones that ordinary EMPs cannot wake. Have a Super EMP ready, or shoot the falling bolt once the wall is on the screen.
- There are ten waves and three boss fights. You can start on any wave. Wake the Network in wave 10 to win. Super EMPs can weaken it, but only ordinary EMPs can finish it.
- You have three lives. Each rank that gets through costs one, and waking the Influencer or reaching 125 points gives one back.
- Lose them all and the color drains out of the screen. Only the glow of the phones is left.

![One of the Awake steps into the aiming line](images/npcsvsemps-play.png)
![A Super NPC with its crowd](images/npcsvsemps-super.png)
![A Signal Surge: only a Super EMP wakes the purple wall](images/npcsvsemps-surge.png)
![The Network, the last boss](images/npcsvsemps-network.png)
![When you lose, only the phones keep their color](images/npcsvsemps-lost.png)

## Manual

The full instructions are in [manual/npcsvsemps-manual.pdf](manual/npcsvsemps-manual.pdf) (or read them [as a web page](manual/npcsvsemps-manual.md)).

## Controls

| Control | Does |
|---|---|
| Joystick left / right | Choose the starting wave on the title screen; move the launcher during play |
| Joystick down | Set off a Super EMP |
| Red button | Start the game; fire an EMP (hold it down to keep firing) |
| GAME SELECT | Choose the starting wave; after a game, return to the title screen |
| GAME RESET | Start a new game on the wave you chose |

## Running it

Download `bin/npcsvsemps.bin` and open it in [Stella](https://stella-emu.github.io/). It is an 8K NTSC cartridge with standard F8 bank switching and no extra hardware, so it should also run from a flash cartridge. It has been run in Stella, but not yet on a real console.

## Version

Build 25, 2026-12-25.

## About

Designed by Robert Gremillion. Contact: https://github.com/rgremill

Made with AI assistance. The game was developed with ChatGPT, by OpenAI, and Claude, by Anthropic. Claude also organized the project files and wrote the manual.

The source code is not part of this repository.

## License

Free to play, share and hack, not to sell: [CC BY-NC-SA 4.0](LICENSE.md). For cartridges or any other commercial use, contact Robert Gremillion first.
