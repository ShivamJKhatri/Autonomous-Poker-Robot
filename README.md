# PokerBot - Autonomous Poker-Dealing Robot
 
An automated poker-dealing robot built on the VEX IQ platform, capable of dealing cards to up to 7 players, running multi-round betting sequences, and tracking game state - entirely without a human dealer.
 
> **95% single-card dispense reliability** across 50 full-game tests · **±5% placement accuracy** at 20 cm range · 4 sensors · 6 modular game functions
 
---
## Overview
 
PokerBot is a fully autonomous poker dealer that eliminates the need for a human dealer and removes the possibility of cheating through sleight of hand. The robot handles all physical card distribution, tracks each player's bet status, manages community card dealing, and determines the winner at the end of each hand.
 
The central engineering challenge was not dealing cards - it was dealing **exactly one card, reliably, every time**. The solution was a custom indexer and flywheel mechanism with active card-separation logic, validated across 50 complete game cycles.
 
---
## What the Robot Looked Like
 
> <img width="3164" height="2063" alt="IMG_0937 (1)" src="https://github.com/user-attachments/assets/a83ac766-8f92-435e-9aee-e57acd203d2b" />
 
---

### Game Logic
- Handles **2 to 7 players**
- Player count selection via touch sensor input on startup
- **3-option betting system**: fold, call, raise — tracked per player per round
- Multi-round dealing: hole cards, flop, turn, river
- **Randomized trash pile distribution** to prevent card counting
- Final winner display on the VEX IQ brain screen

---

### Mechanical
- 360° rotating base for full-table card distribution
- Dual-flywheel shooter for consistent card ejection velocity
- Indexer wheel with active card-separation logic (single-card enforcement)
- Trapdoor card holder with rubber band tensioner for reliable card feeding
---
### Software
- Written in **C++ for VEX IQ**
- Organized into **6 modular functions**, one per game stage
- Real-time sensor fusion: color, distance, bumper, touch
- Synchronized intake and indexer control for single-card dispense
---

## Getting Started
 
1. Clone this repository
2. Open `main.iqcpp` in the VEX IQ C++ IDE
   - Alternatively: open `main.cpp` and paste into the VEX IQ IDE manually
3. Connect your VEX IQ brain via USB
4. Build and download to hardware
5. On startup: use the **touch sensor** to select player count (press once per player, up to 7)
6. Load a shuffled deck into the card holder, close the trapdoor, and press start

