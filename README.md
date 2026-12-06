# game-cartridge
# Game Cartridge

A modular architecture for building character-driven AI experiences: a **fixed world engine** plus **swappable character packs**, like game cartridges.

## Idea

Most custom GPT / chatbot projects tangle the rules of the world together with one character's personality. This project separates them:

- **Engine** — the reusable core: world rules, interaction flow, state handling, and response format. Written once as the system Instructions.
- **Character pack** — a self-contained set of files (persona, speech style, backstory, example dialogue) loaded as Knowledge files. Swap the pack and you get a new character without touching the engine.

## Structure

```
game-cartridge/
├── engine/
│   └── instructions.md        # engine Instructions (system prompt)
├── packs/
│   └── example-character/
│       ├── persona.md         # personality, voice, boundaries
│       ├── backstory.md       # world-facing background
│       └── examples.md        # sample dialogue
└── docs/
    └── pack-format.md         # how to write a new pack
```

## How to use

1. Create a Custom GPT (or any LLM app that supports instructions + knowledge files).
2. Paste `engine/instructions.md` as the Instructions.
3. Upload one character pack from `packs/` as Knowledge files.
4. To switch characters, replace the pack. The engine stays the same.

## Writing your own pack

See `docs/pack-format.md` (to be added). A pack should be self-contained and must not depend on engine internals.

## Status

Early work in progress. The engine draft and a first example pack are being prepared for release.

## License

MIT (planned)
