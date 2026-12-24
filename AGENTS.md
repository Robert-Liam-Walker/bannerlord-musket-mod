# AGENTS.md

Instructions for coding agents working in this repo.

## Project

A C# add-on for Mount & Blade II: Bannerlord 1.5.7. It loads after Empires of Europe 1700 (EoE) and uses that mod's map, weapons and troops. No code exists yet.

## Rules

- Never copy EoE files or decompiled EoE code into this repo, and never edit EoE's files. Refer to its items and troops by ID, and change behavior at runtime with Harmony.
- Never commit TaleWorlds DLLs or other game files. Reference them from the local game install.
- Get permission from the EoE team before any public release.
- The mod is non-commercial. The Bannerlord modding license forbids selling it.
- Never commit API keys or anything in `private/`.

## Technical direction

- Prefer a Harmony prefix or postfix that changes a value. Replace a whole function only when the behavior has to be completely different.
- Avoid work that runs every frame for every soldier. Target 1,000 soldiers on an Intel i7-9700K and RTX 3070 Ti.
- Match short voice commands ("ready", "aim", "fire") locally so they respond immediately. Use a language model only for conversation and complicated orders, and never block the game while waiting for it.
- Keep tuning values such as speed, damage and reload time in a settings file.
- Compare the frame rate with the mod on and off in the same battle before calling a feature done.

## Order of work

1. Get Bannerlord running with EoE.
2. Run a 1,000-musket battle and record the frame rate.
3. Voice orders, marching lines and volleys.
4. Everything else in BACKLOG.md.

The cannon rework is in the backlog. Do not start it until asked.

## Development log

Add an entry here when development work is done: what changed, how it was tested, and what is left. Keep brainstorming and personal notes out of this repo.

### 2026-12-24

- Bannerlord 1.5.7, Harmony and EoE 1700 are downloaded on the development PC. EoE has not been launched yet.
- The .NET 10 SDK is installed. No mod code has been written.
- Next: launch the game with EoE, then run the 1,000-musket test.
