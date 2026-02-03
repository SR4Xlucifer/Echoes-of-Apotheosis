# Death of a Tyrant - Quick Reference Card

## 🎮 GAME AT A GLANCE

**File to Open**: `death-of-a-tyrant.html`  
**Players**: 2  
**Board**: 7×7 grid  
**Goal**: Kill enemy Avatar OR reduce their HP to 0

---

## 👥 THE PIECES (9 per player)

| Emoji | Name | Count | HP | Rank | Movement |
|-------|------|-------|----|----|----------|
| 💀 | Thrall | 4 | 1 | 1 | 1 step forward/diagonal |
| ⚔️ | Sentinel | 2 | 2 | 2 | Up to 2 steps any direction |
| 🗡️ | Harbinger | 1 | 3 | 3 | L-jump (knight move) |
| ⚡ | Archon | 1 | 4 | 4 | Up to 3 steps straight only |
| 👑 | Avatar | 1 | 5 | 5 | 1 step any direction |

**Total HP**: 20 per player

---

## 🎯 TURN STRUCTURE

1. **Select** your piece (click it)
2. **Move** to highlighted tile (costs 1 Soul Essence)
3. **Attack** automatically if moving to enemy tile
4. **Repeat** until out of Soul Essence (3 per turn)
5. **End Turn** (click button)

---

## ⚔️ COMBAT

**Damage Dealt** = Attacker's Rank + Support Bonus  
**Support Bonus** = Number of friendly pieces adjacent to target  
**Retaliation** = Defender deals floor(Rank/2) back if survives

**Example**: Archon (Rank 4) attacks Thrall (Rank 1)
- Archon has 2 allies nearby → Support = 2
- Damage = 4 + 2 = 6
- Thrall has 1 HP → Dies instantly
- No retaliation (dead)

---

## ✨ SOUL SHRINES

**Locations**: (Row 3, Col 0) and (Row 3, Col 6)  
**Effect**: End turn on shrine → +1 Authority  
**Lifespan**: Turns 1-9 only (destroyed by Void at Turn 10)

---

## ⚫ THE VOID

**Trigger**: Every 10 total turns

| Turn | Effect |
|------|--------|
| 10 | Outer ring corrupted (rows 0,6 + cols 0,6) |
| 20 | Second ring corrupted (rows 1,5 + cols 1,5) |
| 30 | Third ring corrupted (rows 2,4 + cols 2,4) |

**What happens**: Tiles turn purple, pieces destroyed, HP subtracted

---

## 🏆 WIN CONDITIONS

1. **Assassination**: Kill enemy Avatar (👑)
2. **Suppression**: Reduce enemy Domain Weight to 0 HP

---

## 📊 THE FIVE PILLARS (Hidden Metrics)

| Pillar | What it tracks |
|--------|---------------|
| ⚔️ **Lethality** | Enemy pieces captured |
| 🎭 **Cunning** | Diagonal/L-jump moves used |
| 🛡️ **Resilience** | Times your pieces survived attacks |
| 👁️ **Authority** | Turns ended on Shrines |
| 💔 **Sacrifice** | Thralls you lost |

*Toggle visibility with sidebar button*

---

## 💡 QUICK TIPS

1. **Protect your Avatar** - It's worth 5 HP and instant-win if killed
2. **Rush the Shrines** - Authority only possible Turns 1-9
3. **Support matters** - Gang up for bonus damage
4. **Evacuate early** - Don't let Void catch your pieces
5. **Center column** - Keep it clear for Avatar mobility

---

## 🎨 VISUAL CUES

| Color | Meaning |
|-------|---------|
| **Teal glow** | Player 1 pieces |
| **Amber glow** | Player 2 pieces |
| **Teal border** | Selected piece / Valid moves |
| **Gold glow** | Soul Shrine |
| **Purple pulse** | Void tile (impassable) |

---

## 🚨 CRITICAL TURNS

- **Turn 9**: Last chance for Shrine Authority
- **Turn 10**: First Void shrink (outer ring destroyed)
- **Turn 19**: Evacuate rows 0,1,5,6
- **Turn 20**: Second Void shrink (cramped board)
- **Turn 29**: Evacuate to center
- **Turn 30+**: Near-impossible gameplay

---

## ⌨️ CONTROLS

- **Click piece** → Select it
- **Click tile** → Move there (if valid)
- **Click End Turn** → Pass to opponent
- **Click Toggle** → Show/hide Five Pillars

---

## 📱 BROWSER SUPPORT

✅ Chrome, Firefox, Edge, Safari (desktop)  
✅ Mobile browsers (responsive design)  
❌ Internet Explorer (not supported)

---

## 🔍 TROUBLESHOOTING

**Pieces won't move?**  
→ Check Soul Essence orbs (need at least 1)

**Can't select piece?**  
→ Make sure it's your turn and your piece

**Void countdown stuck?**  
→ Refresh page (game state in memory only)

**Shrines not working?**  
→ Must END TURN on shrine, not just move there

---

## 📚 FULL DOCUMENTATION

- **MASTER-SUMMARY.md** - Complete overview
- **VISUAL-GUIDE.md** - Diagrams and examples
- **FIXES-APPLIED.md** - Recent updates
- **BOARD-LAYOUT.md** - Strategic positions

---

## 🎯 OPENING STRATEGY

**Fast Shrine Control**:
1. Turn 1: Move Sentinel to (4,0) or (4,6)
2. Turn 2: Move Sentinel to (3,0) or (3,6) ← ON SHRINE
3. End turn → +1 Authority
4. Repeat for 9 turns → +9 Authority total

**Aggressive Rush**:
1. Push Thralls forward immediately
2. Sacrifice Thralls to damage enemy pieces
3. Follow up with Harbinger L-jumps
4. Ignore Shrines, focus on Avatar kill

**Defensive Turtle**:
1. Keep Avatar in back row
2. Form shield wall with Thralls
3. Let opponent overextend
4. Counter-attack after Void shrink

---

## ⏱️ TYPICAL GAME LENGTH

- **Fast game**: 8-15 turns (aggressive play)
- **Normal game**: 15-25 turns (balanced)
- **Long game**: 25-35 turns (defensive)
- **Maximum**: ~40 turns (board too small)

---

## 🎲 LUCK vs SKILL

**No randomness!** Pure strategy game:
- ✅ Perfect information (all pieces visible)
- ✅ Deterministic combat (no dice rolls)
- ✅ Symmetrical setup (fair start)
- ✅ Turn-based (time to think)

Skill factors:
- Positioning
- Resource management (Soul Essence)
- Timing (Void countdown)
- Sacrifice decisions
- Endgame precision

---

**Ready to play? Open `death-of-a-tyrant.html`!** 🎮👑
