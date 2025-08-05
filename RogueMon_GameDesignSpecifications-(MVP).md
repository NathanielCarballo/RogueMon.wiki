## Vision Statement

### Title:
**RogueMon**

### Overview:
**RogueMon** is a fast-paced Pokemon roguelike where you start with a single Pokemon and fight through waves of battles, catching and leveling as you go. Each run is short, but every decision matters. Success unlocks new Pokemon, rewards, and harder challenges.

In future phases, **RogueMon** will expand to include features like guilds, a guild shop, guild battles, competitive and cooperative battle towers (PvP and PvE), and ongoing live features to keep the experience fresh.

### Purpose:
This game is being developed as a personal portfolio project and as something fun and engaging for my family and I to enjoy together. It reflects my passion for Pokemon and game design, while giving me a structured solo development challenge to grow my skills.

## Core Gameplay Features (MVP)
The MVP of RogueMon will include the minimum core systems required to test and demonstrate the game's core loop: starting a run and engaging in Pokemon-style turn-based battles.

#### Includes
- **Starter Selection**: Player chooses from a limited, randomized pool of starter Pokemon at the beginning of each run.
- **Turn-Based Battle System**: Players face off against AI-controlled enemy Pokemon using classic, turn-based mechanics. Each Pokemon can use up to four moves, and damage is calculated based on type effectiveness and basic stats.

#### Excluded in MVP
- No catching or adding Pokemon to your team.
- No leveling or EXP system.
- No abilities, status conditions, items, or held items.
- No team view or roster screen.
- No floor progression, biomes, or boss fights.
- No save system or meta-progression.

The goal of this slice is to proves the battle system works and feels satisfying, laying the groundwork for expanded mechanics in future phases.

## Technical Overview
### Platform
- **Target**: Web-browser (desktop-first, mobile-compatible later)
### Language

| Layer        | Stack                                               |
| ------------ | --------------------------------------------------- |
| Logic        | Python (for core game systems, e.g., battle engine) |
| UI           | React (JavaScript + JSX)                            |
| Data Storage | LocalStorage (no backend or cloud save for MVP)     |

### Assets
- Pokemon sprites, moves, and type data will initially be pulled from PokeAPI.
- Additional or custom sprites, icons, and effects to be determined as development progresses.

## Game Data Scope (Prototype)
The MVP will include a limited Pokemon and move dataset to simplify development while still enabling a complete starter selection and battle loop.

### Starter Pokemon (MVP)

| Name       | Type     | Moves         |
| ---------- | -------- | ------------- |
| Bulbasaur  | Grass    | Tackle, Growl |
| Charmander | Fire     | Tackle, Growl |
| Squirtle   | Water    | Tackle, Growl |
| Pikachu    | Electric | Tackle, Growl |
	Each pokemon will use base stats from Gen 1 or later, sourced from PokeAPI or hardcoded for MVP purposes.

### Moves (Simplified for MVP)

| Move   | Type   | Power | Accuracy | Category                     |
| ------ | ------ | ----- | -------- | ---------------------------- |
| Tackle | Normal | 40    | 100%     | Physical                     |
| Growl  | Normal | --    | 100%     | Status (lowers enemy Attack) |
	Only physical damage and simple stat changes will be implemented at this stage.

## Player Flow (MVP)
The following sequence defines how players mover through the MVP experience of RogueMon, from launching the game to initiating their first battle.

#### Step-by-Step Flow
1. Welcome Screen
	- Input: Players enters a name
	- Save to LocalStorage (no login or cloud.)
2. Main Menu
	- Options: `New Game`, `Load Game` (disabled), Settings (disabled).
	- Only `new game` is functional in MVP.
3. Player Identity Select
	- Choose character gender: Boy or Girl.
	- (Purely cosmetic for MVP.)
4. Starter Selection
	- Choose one of four randomized starter Pokemon:
		→ Bulbasuar, Charmander, Squirtle, Pikachu.
	- Display Pokemon type, sprite, and move preview.
5. Enter Battle Phase
	- Player faces off against one AI-controlled enemy Pokemon (placeholder opponent).
	- Battle uses simplified turn-based mechanics with Tackle/Growl only

## Flowchart Diagram(ASCII)
<img width="495" height="716" alt="image" src="https://github.com/user-attachments/assets/c308fc07-43ea-4b63-a1ee-53754fcd5189" />

## Success Criteria (MVP Completion Checklist)
The following features must be implemented and working correctly for the MVP of RogueMon to be considered complete and playable:
-  [ ] **Player Name Entry** is stored and reflected in the UI
-  [ ] **Main menu screen** displays with:
	-  *New game* -> functional
	-  *Load game* & *Settings* -> present but disabled.
-  [ ] **Character select screen** allows choosing Boy or Girl
-  [ ] **Starter selection screen** shows 4 Pokemon options with preview
-  [ ] **Turn-based battle systems** functions with:
	- Basic AI (random move or best damage)
	- Tackle and Growl logic working
	- HP, move accuracy, and turn order respected
-  [ ] **Win or loss condition** correctly ends battle
-  [ ] **Post-battle feedback** (text popups or summary screen) confirms outcome.

This checklist ensures a complete user journey from title screen -> into battle -> and back out, ready for future layers like catching, floor progression, and rewards.