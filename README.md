# 🏰 Castle Conquest

A strategic multiplayer turn-based castle conquest game with fog of war mechanics.

## 🎮 Game Overview

Castle Conquest is a two-player strategy game where players compete to capture castles on a map. The game features hidden information (fog of war) where you can only see your own castles, making prediction and strategy crucial to victory.

## 🎯 Victory Conditions

Win the game by achieving **ONE** of the following:

1. **Capture the enemy's main castle** (Castle 0 for Blue, Castle 9 for Red)
2. **Control 6 or more castles**

## 🗺️ Map Structure

The game is played on a fixed map with 10 castles:

```
    Castle 0 (Blue Main) 👑
           |
         1   2
          \ / \
           3   4
            \ /|
             5 |
            /| |
           6 7 8
            \|/
    Castle 9 (Red Main) 👑
```

- **Blue Team** starts at Castle 0 (top)
- **Red Team** starts at Castle 9 (bottom)
- **8 Neutral Castles** available to capture

## 👥 Game Setup

1. One player creates a room by entering a **Room Code** and choosing Blue or Red
2. The other player joins using the **same Room Code** and choosing the opposite team
3. Blue team starts first

## 🎲 Game Mechanics

### Units

Each player controls two units:

#### ⚔️ Attacker (A)
- **Movement**: 1 space (adjacent castle only)
- **Purpose**: Capture castles
- **Special**: Can defeat enemy attackers

#### 🛡️ Defender (D)
- **Movement**: Up to 2 spaces (through owned castles only)
- **Purpose**: Block enemy attacks
- **Restriction**: **MUST move every turn** (cannot stay in the same castle)

### Turn Structure

On your turn:
1. Select Attacker (A) or Defender (D)
2. Click on a castle to move your unit
3. Click "End Turn" to pass control to your opponent

You can move both units in any order before ending your turn.

## ⚔️ Combat Rules

### Attacker vs Empty Castle
- **Result**: Attacker captures the castle ✅

### Attacker vs Enemy Defender
- **Result**: Attack fails, attacker returns to original castle ❌

### Attacker vs Enemy Attacker
- **Result**: Enemy attacker returns to original castle, your attacker captures the castle ✅

## 🌫️ Fog of War

**Critical strategic element:**
- You can **ONLY see YOUR own castles** (shown in your team color)
- Enemy castles are **HIDDEN** (appear as neutral gray)
- You **CANNOT see** where enemy Attacker or Defender are located
- You must **predict and guess** enemy positions

## 🧠 Strategy Tips

### For Attackers
- Move carefully - enemy defender locations are unknown
- Time your attacks when you predict the defender has moved away
- Use attacker-vs-attacker combat to your advantage
- Capture neutral castles to expand your territory

### For Defenders
- Must move every turn - create unpredictable patterns
- Protect key chokepoints (Castles 1, 3, 5, 7)
- Don't let your territory become disconnected or defender gets stuck
- Balance between protecting main castle and forward positions

### General Strategy
- **Control Castle 5** - It's the central hub connecting 4 castles
- **Predict enemy movements** - Since you can't see them, anticipation is key
- **Maintain connected territory** - Defender can only move through owned castles
- **Count enemy castles** - Track approximately how many they might control

## 📋 Game Rules Summary

| Rule | Description |
|------|-------------|
| **Attacker Movement** | 1 space to adjacent castle |
| **Defender Movement** | Up to 2 spaces through owned castles |
| **Defender Must Move** | Cannot stay in same castle |
| **A vs Empty** | Capture successful |
| **A vs Enemy D** | Attack fails, A returns home |
| **A vs Enemy A** | Enemy A returns home, you capture |
| **Fog of War** | Can only see your own castles |
| **Win Condition 1** | Capture enemy main castle |
| **Win Condition 2** | Control 6+ castles |

## 🎨 Visual Guide

- 🔵 **Blue circles** = Your castles (if playing Blue)
- 🔴 **Red circles** = Your castles (if playing Red)
- ⚪ **Gray circles** = Unknown (could be neutral or enemy)
- 👑 **Gold border** = Main castle
- ⚔️ **Sword icon** = Your attacker position
- 🛡️ **Shield icon** = Your defender position

## 🤝 Contributing

Feel free to fork this project and submit pull requests for improvements!

## 📜 License

MIT License - Feel free to use and modify this game.

## 🎉 Have Fun!

May the best strategist win! Remember: **Information is power** - use the fog of war to your advantage and always stay one step ahead of your opponent!

---

**Play now and conquer the castles!** 🏰⚔️🛡️