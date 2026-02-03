# Death of a Tyrant - Inventory & Corrupted Shrines System

## 💎 INVENTORY SYSTEM (MEMORIES & ECHOES)

**Role**: Senior Game Systems Engineer  
**Version**: `death-of-a-tyrant-premium.html` (Inventory Edition)  
**Date**: 2026-02-03

---

## 🎯 SYSTEM OVERVIEW

The Inventory System adds **loot drops**, **consumable items**, and **corrupted shrines** to create a deeper strategic layer. Players collect Memories (buffs) and Echoes (summons) from defeated enemies, which can be used tactically by spending shards and AP.

---

## 📦 ITEM TYPES

### **MEMORIES** (Scroll Icon 📜)

Consumable buffs that enhance your forces:

#### **Memory of Speed** (Minor)
- **Cost**: 15 shards + 1 AP
- **Effect**: +1 movement range to ALL friendly pieces for one turn
- **Drop**: 30% from Thralls/Sentinels
- **Use Case**: Mobility boost for positioning

#### **Memory of Power** (Greater)
- **Cost**: 25 shards + 1 AP
- **Effect**: +2 damage to ALL friendly pieces on their next attack
- **Drop**: 40% from Harbingers/Archons
- **Use Case**: Devastating assault wave

#### **Memory of Restoration** (Greater)
- **Cost**: 20 shards + 1 AP
- **Effect**: Restore +2 HP to ALL damaged pieces
- **Drop**: 10% from Harbingers/Archons
- **Use Case**: Mass healing after battles
- **Pillar**: +1 Resilience when used

---

### **ECHOES** (Ghost Icon 👻)

Summon fallen warriors near your Avatar:

#### **Echo of the Fallen**
- **Cost**: 30 shards + 1 AP
- **Effect**: Summon a Thrall adjacent to Avatar
- **Drop**: 10% from Harbingers/Archons
- **Constraint**: Summoned unit can't act this turn

#### **Echo of the Guardian**
- **Cost**: 40 shards + 1 AP
- **Effect**: Summon a Sentinel adjacent to Avatar
- **Drop**: 50% from Avatars (guaranteed drop type)
- **Constraint**: Summoned unit can't act this turn

#### **Godly Echo**
- **Cost**: 50 shards + 1 AP
- **Effect**: Summon a Harbinger adjacent to Avatar
- **Drop**: 50% from Avatars (guaranteed drop type)
- **Constraint**: Summoned unit can't act this turn
- **Pillar**: +1 Cunning when summoned

---

## 🎲 LOOT DROP SYSTEM

### **Drop Tables**

```javascript
THRALL/SENTINEL:
  30% → Memory of Speed

HARBINGER/ARCHON:
  40% → Memory of Power
  10% → Memory of Restoration
  10% → Echo of the Fallen
  (40% no drop)

AVATAR:
  50% → Godly Echo (Harbinger)
  50% → Echo of the Guardian (Sentinel)
  (100% guaranteed drop!)
```

### **Loot Mechanics**

**When Triggered**: Only when a piece is **killed in combat** (not by Void)

**Process**:
1. Piece dies in combat
2. Roll random number
3. Check against drop table
4. Add item to killer's inventory (if space available)
5. Log to Chronicle

**Example**:
```
Archon kills Harbinger
→ Roll: 0.35 (35%)
→ Check table: 0.35 < 0.4 (40% for Memory of Power)
→ Drop: Memory of Power
→ Chronicle: "🎁 Player 1: Looted 📜 Memory of Power!"
```

---

## 🎒 INVENTORY MANAGEMENT

### **Capacity**

- **Max Size**: 3 items per player
- **Overflow**: If inventory full, loot is discarded
- **Log**: "📦 Player 1: Inventory full! Memory of Speed discarded."

### **UI Display**

**Location**: Sidebar panel "MEMORIES & ECHOES"

**Layout**:
```
╔════════════════════════════╗
║  MEMORIES & ECHOES         ║
║                            ║
║  Player 1:                 ║
║  [📜 15💎] [👻 30💎] [  ]  ║
║                            ║
║  Player 2:                 ║
║  [📜 25💎] [📜 20💎] [  ]  ║
╚════════════════════════════╝
```

**Interactions**:
- Click item to use
- Hover for tooltip (name, description, cost)
- Purple hover glow effect

---

## 💰 ITEM USAGE

### **Cost Structure**

**All items require**:
- Shard cost (15-50 shards)
- 1 AP (Soul Essence)

**Validation**:
- Check player has enough shards
- Check player has ≥1 AP
- If insufficient, show error message

### **Usage Flow**

```
1. Player clicks item in inventory
2. Check resources
3. Deduct cost (shards + AP)
4. Apply effect immediately
5. Remove item from inventory
6. Update UI
7. Log to Chronicle
```

---

## ⛩️ CORRUPTED SHRINES

### **The Corruption**

**Trigger**: When a shrine's ring (Ring 2) is consumed by the Void

**Effect**:
- Shrine tile remains playable (NOT voided)
- Shrine gains purple/black corruption glow
- Shrine becomes dangerous (Void Burn active)

**Visual**: Dark purple pulsing animation with black inner shadow

---

### **Void Burn Mechanic**

**When**: At the END of each player's turn

**Damage**: -1 HP to any piece on a corrupted shrine

**Process**:
```javascript
1. Turn ends
2. Check shrines (3,0) and (3,6)
3. For each corrupted shrine:
   a. If piece present and belongs to ending player
   b. Deal -1 HP
   c. If piece survives: +1 Authority
   d. If piece dies: Remove from board
4. Recalculate Domain Weight
```

**Example**:
```
Round 11 (Ring 2 consumed at Round 10)

Player 1 ends turn with Harbinger on (3,0):
  Harbinger HP: 3 → 2 (Void Burn!)
  +1 Authority (survived corruption)
  Chronicle: "⚫🔥 Player 1: Harbinger suffers Void Burn! (3 → 2 HP)"

Player 2 ends turn with Thrall on (3,6):
  Thrall HP: 1 → 0 (DESTROYED!)
  Chronicle: "⚫💀 Player 2: Thrall consumed by Void Burn!"
```

---

### **Strategic Implications**

**Risk/Reward**:
- ✅ Shrine still gives +5 shards per turn
- ✅ Shrine still allows siphoning (now only 25 shards!)
- ❌ Takes -1 HP every turn
- ❌ Can kill weak pieces

**Viable Strategies**:
1. **High HP Tank**: Use Avatar (5 HP) to hold corrupted shrine for 5 rounds
2. **Rotating Guard**: Swap pieces each turn to spread damage
3. **Abandon**: Leave corrupted shrines empty
4. **Heal Loop**: Use Memory of Restoration to counter burn

---

## 📊 PILLAR INTEGRATION

### **Authority**

**Increment When**:
- Player survives Void Burn on piece
- Player uses Shrine Buff (siphon)

**Rationale**: Commanding power in dangerous sacred spaces

---

### **Cunning**

**Increment When**:
- Echo is summoned via item use

**Rationale**: Tactical use of spectral reinforcements

---

### **Resilience**

**Increment When**:
- Memory of Restoration is used

**Rationale**: Healing and preserving forces

---

## 🧪 TEST SCENARIOS

### **Test 1: Loot Drop**

```
Setup: Archon (P1) vs Harbinger (P2)

Combat:
  Archon attacks Harbinger
  Harbinger HP: 3 - 2 = 1 (survives)
  Harbinger retaliates: Archon survives

Second Attack:
  Archon attacks Harbinger again
  Harbinger HP: 1 - 2 = -1 (DESTROYED!)

Loot Roll:
  Random: 0.25 (25%)
  Table: 40% Memory of Power
  Result: 0.25 < 0.40 → DROP!

Outcome:
  ✅ P1 Inventory: [📜 Memory of Power]
  📜 Chronicle: "🎁 Player 1: Looted 📜 Memory of Power!"
```

---

### **Test 2: Memory of Power Usage**

```
Setup:
  P1 has Memory of Power in inventory
  P1 Shards: 50
  P1 AP: 2

Action:
  Click Memory of Power

Cost Deduction:
  Shards: 50 → 25
  AP: 2 → 1

Effect:
  All P1 pieces gain tempDamageBonus = 2
  
Next Combat:
  Thrall attacks Sentinel
  Damage: 1 (base) + 0 (support) + 2 (temp bonus) = 3!
  Sentinel HP: 2 - 3 = -1 (DESTROYED in one hit!)

After Attack:
  Thrall.tempDamageBonus cleared
  Back to normal damage
```

---

### **Test 3: Echo Summoning**

```
Setup:
  P2 has Echo of the Fallen
  P2 Avatar at (3,3)
  Empty tiles: (2,2), (2,3), (2,4), (3,2), (3,4), (4,2), (4,3), (4,4)

Action:
  Click Echo of the Fallen

Cost:
  Shards: 60 → 30
  AP: 3 → 2

Summon:
  Random spot: (2,3)
  Thrall created with hasMoved = true
  +1 Cunning to P2

Result:
  ✅ Thrall at (2,3)
  ❌ Thrall can't move this turn
  ✅ Can move next turn
  📜 Chronicle: "👻 Player 2: Echo summoned Thrall at (2,3)!"
```

---

### **Test 4: Corrupted Shrine - Void Burn**

```
Setup:
  Round 10: Ring 2 consumed
  Shrine (3,0) marked as corrupted
  P1 Harbinger on (3,0) with 2 HP

Turn End:
  P1 ends turn
  Void Burn triggers
  Harbinger HP: 2 → 1

Outcome:
  ✅ Harbinger survives
  ✅ +1 Authority to P1
  🔥 Chronicle: "⚫🔥 Player 1: Harbinger suffers Void Burn! (2 → 1 HP)"

Next Turn End:
  Void Burn again
  Harbinger HP: 1 → 0 (DEAD!)

Outcome:
  ❌ Harbinger destroyed
  💀 Chronicle: "⚫💀 Player 1: Harbinger consumed by Void Burn!"
  ❌ NO Authority (didn't survive)
```

---

### **Test 5: Inventory Full**

```
Setup:
  P1 Inventory: [Memory A, Memory B, Echo C] (3/3 FULL)
  P1 kills Harbinger
  Loot roll succeeds: Memory of Power

Outcome:
  ❌ Item discarded
  📦 Chronicle: "📦 Player 1: Inventory full! Memory of Power discarded."
  
Strategy:
  Use an item to make space before killing more enemies
```

---

### **Test 6: Siphon Cost Reduced**

```
Old Cost: 50 shards + 1 AP
New Cost: 25 shards + 1 AP

Impact:
  More frequent siphoning
  Easier to get buffs
  Corrupted shrines more attractive (siphon still works!)

Example:
  P1 on corrupted shrine (3,0)
  Takes -1 HP per turn (Void Burn)
  Can still siphon for only 25 shards
  Gets random buff (TIME/ATTACK/HEAL)
  Risk/reward balanced
```

---

## ✅ IMPLEMENTATION CHECKLIST

- [x] Item types defined (6 types)
- [x] Loot tables created
- [x] rollForLoot() function
- [x] addItemToInventory() function
- [x] useItem() function
- [x] applyItemEffect() function (4 effects)
- [x] summonEcho() function
- [x] updateInventoryUI() function
- [x] Inventory state tracking
- [x] MAX_INVENTORY_SIZE = 3
- [x] Corrupted shrines state
- [x] Buff cost reduced to 25
- [ ] Loot drop integrated in combat
- [ ] Void burn in handleEndTurn
- [ ] checkVoidShrink shrine protection
- [ ] Inventory UI in sidebar HTML
- [ ] Corrupted shrine CSS
- [ ] renderBoard corruption glow
- [ ] Pillar metrics updated

---

## 🏆 SYSTEM BENEFITS

**Strategic Depth**:
- ✅ Killing enemies now has extra reward
- ✅ Resource management (inventory slots)
- ✅ Timing decisions (when to use items)
- ✅ High-risk shrine control (corrupted burn)

**Tactical Options**:
- ✅ Mass buffs for coordinated strikes
- ✅ Emergency healing
- ✅ Reinforcement summoning
- ✅ Shrine gambling (burn vs siphon)

**Player Engagement**:
- ✅ Exciting loot moments
- ✅ Decision-making tension
- ✅ Comeback mechanics
- ✅ Late-game power spikes

---

**INVENTORY SYSTEM: STRATEGIC DEPTH UNLOCKED!** 📦👻✨

**See `.gemini/INVENTORY-INTEGRATION-GUIDE.md` for implementation steps!**
