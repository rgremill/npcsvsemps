# NPCs vs. EMPs

A fixed shooter for the Atari 2600, in 4K. Wake up the phone zombies before they walk right over you.

![NPCs vs. EMPs title screen](images/npcsvsemps-title.png)

## The game

- Ranks of gray people, all staring at their phones, march down the screen toward your defense line.
- Fire EMPs from the launcher at the bottom. Each hit wakes one person, who bursts into color and leaves the march.
- Only one EMP can be in the air at a time, so a miss costs you time.
- They come alone, in pairs, in trios and in split pairs. Some drift, some turn late and some zigzag.
- From wave 5, Super NPCs with red phones need two hits: one to stun, and one to wake them once they start running.
- You have three shields. Each rank that gets through costs one.
- There are nine waves, each faster than the last, and you can start on any of them. Finish wave 9 to win.
- Score: one point for each person you wake. A perfect game from wave 1 is 403.

![A game in progress](images/npcsvsemps-play.png)
![The end of a lost game](images/npcsvsemps-over.png)

## Manual

The full instructions are in [manual/npcsvsemps-manual.pdf](manual/npcsvsemps-manual.pdf) (or read them [as a web page](manual/npcsvsemps-manual.md)).

## Controls

| Control | Does |
|---|---|
| Joystick left / right | Choose the starting wave on the title screen; move the launcher during play |
| Red button | Start the game; fire an EMP (hold it down to keep firing) |
| GAME SELECT | Choose the starting wave; after a game, return to the title screen |
| GAME RESET | Start a new game on the wave you chose |

## Running it

Download `bin/npcsvsemps.bin` and open it in [Stella](https://stella-emu.github.io/). It is a plain 4K NTSC cartridge with no extra hardware, so it should also run from a flash cartridge. It has been tested in Stella, but not yet on a real console.

## Version

Build 2, 2026-12-22.

## About

Designed by Robert Gremillion. Contact: https://github.com/rgremill

Made with AI assistance. The game was developed with ChatGPT, by OpenAI. Claude, by Anthropic, organized the project files and wrote the manual.

The source code is not part of this repository.

## License

Free to play, share and hack, not to sell: [CC BY-NC-SA 4.0](LICENSE.md). For cartridges or any other commercial use, contact Robert Gremillion first.
