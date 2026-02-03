# Death of a Tyrant - Siphoning of the Shrine Documentation

## ✨ SIPHONING OF THE SHRINE

**Role**: Senior Game Systems Engineer  
**Version**: `death-of-a-tyrant-premium.html` (Siphon Edition)  
**Date**: 2026-02-03

---

## 🎯 SYSTEM OVERVIEW

**Siphoning of the Shrine** is an interactive mechanic that allows players to spend Aether Shards and AP to receive random powerful buffs from the Weaver. It adds strategic depth by creating meaningful resource spending decisions.

**Core Concept**: Trade resources for divine intervention

---

## ⚙️ CONFIGURATION

### **Constants**

```javascript
const BUFF_COST = 50;  // Aether Shards required
const BUFF_TYPES = ['TIME', 'ATTACK', 'HEAL'];  // Equal probability (33.3% each)
const TIME_BUFF_AMOUNT = 30;  // seconds
```

### **State Tracking**

```javascript
gameState.hasSiphonedThisTurn: { 1: false, 2: false }  // Per-player limit
gameState.siphonAvailable: false  // UI flag
gameState.selectedSiphonPiece: null  // Currently selected piece for siphon
```

---

## 🎮 TRIGGER CONDITIONS

### **Eligibility Requirements**

Players can siphon when **ALL** of the following are true:

1. ✅ **Shrine Location**: Piece is on a shrine `(3,0)` or `(3,6)`
2. ✅ **Piece Rank**: Harbinger (rank 3), Archon (rank 4), or Avatar (rank 5)
3. ✅ **Resources**: Player has ≥50 Aether Shards
4. ✅ **Action Points**: Player has ≥1 AP (Soul Essence)
5. ✅ **Turn Limit**: Player hasn't siphoned this turn
6. ✅ **Piece Status**: Piece hasn't moved this turn

```javascript
function canSiphon(piece, row, col) {
    if (!isShrine(row, col)) return false;  // Must be on shrine
    
    const rank = PIECE_TYPES[piece.type].rank;
    if (rank < 3) return false;  // Harbinger/Archon/Avatar only
    
    const player = piece.player;
    const shards = player === 1 ? gameState.player1Shards : gameState.player2Shards;
    if (shards < BUFF_COST) return false;  // Need 50+ shards
    
    if (gameState.soulEssence < 1) return false;  // Need 1+ AP
    if (gameState.hasSiphonedThisTurn[player]) return false;  // Once per turn
    if (piece.hasMoved) return false;  // Piece can't have acted
    
    return true;
}
```

---

## 🎲 BUFF SYSTEM

### **Random Selection**

Each buff has **equal 33.3% probability**:

```javascript
const buffType = BUFF_TYPES[Math.floor(Math.random() * BUFF_TYPES.length)];
```

---

### **BUFF 1: TIME** ⏱️

**Effect**: Adds 30 seconds to player's Abyss Timer

**Implementation**:
```javascript
if (player === 1) {
    gameState.player1Time += 30;
} else {
    gameState.player2Time += 30;
}
updateTimerDisplay();
```

**Message**:
```
⏱️ THE WEAVER GRANTS YOU TIME

+30 seconds added to your Abyss Timer.
```

**Chronicle**:
```
⏱️ Player 1: Siphoned Time (+30s)
```

**Strategic Value**: Extends game time, especially valuable when low on clock

---

### **BUFF 2: ATTACK** ⚔️

**Effect**: Permanently increases a random friendly piece's attack by +1

**Implementation**:
```javascript
const friendlyPieces = [];  // Collect all alive friendly pieces
gameState.board.forEach((rowArr, r) => {
    rowArr.forEach((cell, c) => {
        if (cell.piece && cell.piece.player === player && cell.piece.currentHp > 0) {
            friendlyPieces.push({ piece: cell.piece, row: r, col: c });
        }
    });
});

if (friendlyPieces.length > 0) {
    const selected = friendlyPieces[Math.floor(Math.random() * friendlyPieces.length)];
    if (!selected.piece.attackBonus) selected.piece.attackBonus = 0;
    selected.piece.attackBonus++;  // Permanent +1 ATK
}
```

**Message**:
```
⚔️ THE WEAVER GRANTS YOU STRENGTH

Harbinger at (3,4)
attack permanently increased by +1!
```

**Chronicle**:
```
⚔️ Player 1: Siphoned Strength (Harbinger +1 ATK)
```

**Combat Integration**:
```javascript
// In calculateCombat():
const attackBonus = attacker.attackBonus || 0;
const attackerDamage = baseDamage + supportBonus + attackBonus;
```

**Example**:
```
Harbinger base damage: 2
+ Support bonus: 1
+ Attack buff: 1
= Total damage: 4!
```

**Strategic Value**: Makes a piece permanently stronger, stacks infinitely

---

### **BUFF 3: HEAL** 💚

**Effect**: Restores +1 HP to a random damaged friendly piece

**Implementation**:
```javascript
const damagedPieces = [];  // Find pieces with HP < max
gameState.board.forEach((rowArr, r) => {
    rowArr.forEach((cell, c) => {
        if (cell.piece && cell.piece.player === player && cell.piece.currentHp > 0) {
            const maxHp = PIECE_TYPES[cell.piece.type].hp;
            if (cell.piece.currentHp < maxHp) {
                damagedPieces.push({ piece: cell.piece, row: r, col: c });
            }
        }
    });
});

if (damagedPieces.length > 0) {
    const selected = damagedPieces[Math.floor(Math.random() * damagedPieces.length)];
    selected.piece.currentHp++;
    calculateDomainWeights();  // Update domain weight immediately
}
```

**Message**:
```
💚 THE WEAVER GRANTS YOU LIFE

Sentinel at (2,3)
restored +1 HP!
```

**Chronicle**:
```
💚 Player 1: Siphoned Life (Sentinel +1 HP)
```

**Fallback**: If no damaged pieces exist, defaults to TIME buff:
```
⏱️ THE WEAVER GRANTS YOU TIME

(No wounded pieces)
+30 seconds added to your Abyss Timer.
```

**Strategic Value**: Recovers Domain Weight, saves valuable pieces

---

## 💰 COST DEDUCTION

### **Resources Consumed**

```javascript
// Deduct 50 shards
if (player === 1) {
    gameState.player1Shards -= 50;
} else {
    gameState.player2Shards -= 50;
}

// Deduct 1 AP
gameState.soulEssence--;

// Mark as used this turn
gameState.hasSiphonedThisTurn[player] = true;

// Mark piece as having acted
piece.hasMoved = true;
```

**Result**:
- Player loses 50 💎 Aether Shards
- Player loses 1 ⚡ Soul Essence (AP)
- Piece can't move this turn
- Can't siphon again this turn

---

## 🎨 UI & VISUAL FEEDBACK

### **Siphon Button**

**Appearance**:
```html
<button onclick="performSiphon()">
    ✨ SIPHON POWER ✨
    <div>Costs: 50💎 + 1AP</div>
</button>
```

**Styling**:
- Purple gradient background
- Glowing purple border
- Floating animation (up/down)
- Hover effect (scale + glow)
- Positioned at bottom center

**CSS Animation**:
```css
@keyframes siphon-float {
    0%, 100% {
        transform: translateY(0px);
    }
    50% {
        transform: translateY(-10px);
    }
}
```

**Visibility**:
- Only appears when `canSiphon()` returns true
- Hidden when conditions not met
- Updated by `updateUI()`

---

### **Shrine Pulse Effect**

When siphon is performed, shrine tile pulses with purple energy:

```css
@keyframes siphonPulse {
    0%, 100% {
        box-shadow: 0 0 20px rgba(139, 92, 246, 0.6), 
                    inset 0 0 15px rgba(139, 92, 246, 0.3);
    }
    50% {
        box-shadow: 0 0 40px rgba(139, 92, 246, 1), 
                    inset 0 0 25px rgba(139, 92, 246, 0.6);
    }
}

.siphon-pulse {
    animation: siphonPulse 1s ease-in-out;
}
```

---

## 🔄 TURN RESET

### **State Clear**

At the end of each turn:

```javascript
function handleEndTurn() {
    // ... existing code ...
    
    // Reset siphoning state for new turn
    gameState.hasSiphonedThisTurn[gameState.currentPlayer] = false;
    gameState.siphonAvailable = false;
    gameState.selectedSiphonPiece = null;
}
```

This allows the player to siphon again on their next turn.

---

## 🧪 TEST SCENARIOS

### **Test 1: Successful Siphon (TIME)**

```
Setup:
  - Player 1 has 75 Aether Shards
  - Player 1 has 2 AP
  - Harbinger on shrine (3,0)
  - Timer: 2:30 remaining

Action:
  1. Click Harbinger at (3,0)
  2. ✨ SIPHON POWER button appears
  3. Click button

RNG: TIME (33.3% chance)

Result:
  ✅ Shards: 75 → 25
  ✅ AP: 2 → 1
  ✅ Timer: 2:30 → 3:00 (+30s)
  ✅ Harbinger marked as moved
  ✅ hasSiphonedThisTurn[1] = true
  ✅ Message: "THE WEAVER GRANTS YOU TIME"
  ✅ Chronicle: "⏱️ Player 1: Siphoned Time (+30s)"
```

---

### **Test 2: Successful Siphon (ATTACK)**

```
Setup:
  - Player 2 has 100 shards
  - Player 2 has 3 AP
  - Avatar on shrine (3,6)
  - Friendly pieces: Avatar, Archon, 2x Thrall

Action:
  1. Click Avatar at (3,6)
  2. Button appears
  3. Click button

RNG: ATTACK (33.3% chance)
     Selected: Archon (random from 4 pieces)

Result:
  ✅ Shards: 100 → 50
  ✅ AP: 3 → 2
  ✅ Archon.attackBonus = 1
  ✅ Archon damage: 2 → 3 (permanently)
  ✅ Message: "Archon at (4,2) attack increased!"
  ✅ Chronicle: "⚔️ Player 2: Siphoned Strength (Archon +1 ATK)"
```

---

### **Test 3: Successful Siphon (HEAL)**

```
Setup:
  - Player 1 has 60 shards
  - Player 1 has 1 AP
  - Archon on shrine (3,0)
  - Damaged pieces:
    * Sentinel: 1/2 HP
    * Harbinger: 2/3 HP

Action:
  1. Click Archon
  2. Button appears
  3. Click button

RNG: HEAL (33.3% chance)
     Selected: Harbinger (random from 2 damaged)

Result:
  ✅ Shards: 60 → 10
  ✅ AP: 1 → 0
  ✅ Harbinger HP: 2/3 → 3/3
  ✅ Domain Weight recalculated (increases by 1)
  ✅ Message: "Harbinger at (5,1) restored +1 HP!"
  ✅ Chronicle: "💚 Player 1: Siphoned Life (Harbinger +1 HP)"
```

---

### **Test 4: Heal Fallback (No Damaged Pieces)**

```
Setup:
  - All pieces at full HP
  - Player has resources for siphon

Action:
  Perform siphon → RNG selects HEAL

Result:
  ❌ No damaged pieces found
  ✅ Automatically defaults to TIME buff
  ✅ +30 seconds added
  ✅ Message: "THE WEAVER GRANTS YOU TIME (No wounded pieces)"
  ✅ Chronicle: "⏱️ Player 1: Siphoned Time (+30s) [default]"
```

---

### **Test 5: Insufficient Resources**

```
Setup:
  - Player has 40 shards (need 50)
  - Harbinger on shrine

Action:
  Click Harbinger

Result:
  ❌ canSiphon() returns false
  ❌ Button does NOT appear
  ✅ Normal movement options shown
```

---

### **Test 6: Wrong Piece Type**

```
Setup:
  - Player has 100 shards
  - Sentinel (rank 2) on shrine

Action:
  Click Sentinel

Result:
  ❌ canSiphon() returns false (rank < 3)
  ❌ Button does NOT appear
  ✅ Can move Sentinel normally
```

---

### **Test 7: Already Siphoned This Turn**

```
Setup:
  - Player has 150 shards
  - Harbinger on shrine (3,0)
  - Already used siphon this turn

Action:
  Click Harbinger

Result:
  ❌ hasSiphonedThisTurn[player] = true
  ❌ canSiphon() returns false
  ❌ Button does NOT appear
  ⏳ Can siphon again next turn
```

---

### **Test 8: Piece Already Moved**

```
Setup:
  - Harbinger on shrine
  - Player moved Harbinger this turn

Action:
  Click Harbinger

Result:
  ❌ piece.hasMoved = true
  ❌ "This soul is spent" message appears
  ❌ Can't select piece at all
```

---

### **Test 9: Attack Buff Stacking**

```
Turn 1:
  Siphon → ATTACK → Thrall gains +1 ATK
  Thrall damage: 1 → 2

Turn 5:
  Siphon again → ATTACK → Same Thrall selected
  Thrall damage: 2 → 3

Turn 10:
  Siphon again → ATTACK → Same Thrall selected
  Thrall damage: 3 → 4

Thrall becomes a killing machine!
```

---

## ⚠️ TECHNICAL CONSTRAINTS

### **One Action Per Piece**

Siphoning counts as the piece's action for the turn:

```javascript
piece.hasMoved = true;  // Piece can't move after siphoning
```

**Behavior**:
- ❌ Can't siphon then move
- ❌ Can't move then siphon
- ✅ Must choose: siphon OR move

---

### **Once Per Turn**

Players can only siphon once per turn:

```javascript
gameState.hasSiphonedThisTurn[player] = true;
```

**Behavior**:
- Even with 2 pieces on shrines
- Even with 200+ shards
- Even if first siphon piece dies
- Resets next turn

---

### **Shrine Capture vs Siphon**

**Shrine Rewards (Automatic)**:
- Awarded at turn end
- +5 shards per shrine held
- Happens every turn
- No cost

**Siphon (Manual Action)**:
- Costs 50 shards + 1 AP
- Must be deliberately triggered
- Random buff reward
- Once per turn

**Example**:
```
Turn Start:
  Harbinger on shrine (3,0)

Options:
  A) Move Harbinger → Lose shrine next turn
  B) Keep Harbinger → +5 shards at turn end
  C) Siphon → Lose 50 shards, gain buff, piece spent
```

---

## 📊 STRATEGIC DEPTH

### **When to Siphon**

**Good Times**:
- ✅ Low on time (<1 minute)
- ✅ Have excess shards (150+)
- ✅ Need healing urgently
- ✅ Want to power up key piece
- ✅ Safe position (not under attack)

**Bad Times**:
- ❌ Low on shards (<60)
- ❌ Need AP for critical move
- ❌ Shrine under siege
- ❌ Early game (shards better saved)

---

### **Risk/Reward Analysis**

**Cost**: 50 shards + 1 AP + piece action

**Potential Rewards**:
- TIME: +30s (worth ~60 shards in value)
- ATTACK: +1 ATK permanently (worth 100+ shards)
- HEAL: +1 HP (worth 25-50 shards + domain weight)

**Average Value**: ~70 shards worth of benefit
**Net Gain**: +20 shards value on average

**Conclusion**: Slightly favorable trade-off, but RNG dependent

---

## ✅ IMPLEMENTATION CHECKLIST

- [x] BUFF_COST constant defined
- [x] hasSiphonedThisTurn state tracking
- [x] BUFF_TYPES array created
- [x] canSiphon() function implemented
- [x] performSiphon() function implemented
- [x] TIME buff logic
- [x] ATTACK buff logic
- [x] HEAL buff logic
- [x] HEAL fallback to TIME
- [x] Cost deduction logic
- [x] Siphon button UI created
- [x] siphon-float animation
- [x] siphon-pulse animation
- [x] Button visibility in updateUI
- [x] selectPiece integration
- [x] handleEndTurn reset
- [x] Attack bonus in combat
- [x] Visual effects (shrine pulse)
- [x] Weaver messages
- [x] Chronicle logging

---

## 🏆 FINAL RESULT

**Complete Siphoning system with**:
- ✅ **Strategic Resource Spending** (50 shards + 1 AP)
- ✅ **Random Buff Rewards** (TIME/ATTACK/HEAL)
- ✅ **Visual Feedback** (button + shrine pulse)
- ✅ **Balanced Constraints** (once per turn, eligible pieces only)
- ✅ **Combat Integration** (permanent attack buffs)
- ✅ **Smart Fallbacks** (HEAL → TIME if no wounded)

**System Quality**:
- ✨ **Strategic** (meaningful decisions)
- 🎲 **Exciting** (RNG creates varied outcomes)
- ⚖️ **Balanced** (fair cost/benefit)
- 🎨 **Premium** (beautiful UI)
- ✅ **Production-Ready**

---

**SIPHON THE POWER OF THE SHRINES!** ✨⚡💎
