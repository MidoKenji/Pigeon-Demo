# Pigeon Voice Game

*(working title)*

A short art game. You stand in a simple room. On the other side of a pane of glass is a pigeon, and you talk to it. It may or may not listen.

Inspired by the voice-controlled PS2 game *Lifeline*, where speaking into a microphone was the only way to play.

> **Status:** pre-production. The room, the pigeon and the voice pipeline are all still being set up. Nothing here is playable yet.

---

## Concept

- One room, built in TrenchBroom, with a glass pane between you and the pigeon.
- Voice is the only input. You speak, the pigeon reacts.
- The pigeon has a mind of its own: it sometimes ignores you, and it reacts to things it doesn't understand.
- Everything runs offline. No accounts, no network.

## How it works

Voice control is three jobs chained together:

1. **Speech to text.** An offline Whisper model turns microphone audio into text.
2. **Text to intent.** A small parser matches the text against a closed list of commands, with synonyms and fuzzy matching.
3. **Intent to behaviour.** The pigeon's state machine decides how to react and plays an animation.

```
mic -> Whisper (own thread) -> text -> CommandParser -> intent -> PigeonBrain -> animation
```

Only text crosses from the speech node to the game logic, so the recogniser can be swapped, or faked with a debug text box, without touching the rest of the game.

## Tech

| Area | Choice |
|---|---|
| Engine | Godot 4 (exact version: TBD) |
| Language | GDScript |
| Platform | Windows |
| Room | TrenchBroom `.map`, imported with a Godot map importer (FuncGodot or similar, TBD) |
| Speech recognition | [Godot Whisper](https://github.com/appsinacup/godot-whisper) addon, tiny or base model |
| Renderer | Forward+ |

## Draft commands

These are a starting point and will change after playtesting.

| Intent | Example phrases |
|---|---|
| CALL | come here, come over, over here |
| LOOK | look at me, hey, hello |
| PECK | peck, eat, food |
| SPIN | spin, turn around |
| SLEEP | sleep, go to sleep, rest |
| STOP | stop, stay, wait |

## Requirements

- Windows 10 or 11 (64-bit)
- A working microphone

## Setup (for development)

1. Install Godot 4 (use the version listed above once it is pinned).
2. Clone this repository and open the project in Godot.
3. Install the Godot Whisper addon and download a language model (tiny or base) inside the editor.
4. Make sure your microphone is selected in your system audio settings.
5. Run the main scene.

Model files are not committed to the repository. See the addon's documentation for where they are stored.

## Roadmap

- [ ] Project setup and TrenchBroom importer
- [ ] Room blockout in Godot
- [ ] Glass pane and pigeon placement
- [ ] Voice prototype (mic to transcript on screen)
- [ ] Command parser and synonym table
- [ ] Pigeon state machine and animations
- [ ] On-screen transcript and listening indicator
- [ ] Optimisation and testing on a lower-spec machine
- [ ] Windows build and Twitter showcase

## Credits

- **Pigeon model:** "Pigeon" by FourthGreen on [Sketchfab](https://sketchfab.com/3d-models/pigeon-5884a0f5200c44ceaa7d0399bea577f9), licensed under [Creative Commons Attribution](https://creativecommons.org/licenses/by/4.0/). Changes made: *(update as you modify it)*.
- **Speech to text:** [Godot Whisper](https://github.com/appsinacup/godot-whisper) (MIT) and OpenAI's Whisper models.
- **Inspiration:** *Lifeline* (Konami, PS2).

## License

*(To be decided. The code license is separate from the pigeon model's CC BY license.)*
