# Calculation Formulas & Logic

This document details all calculation formulas used in the Hytale Equipment Calculator.

## Table of Contents

- [DPS Calculation](#dps-calculation)
- [Damage Calculation](#damage-calculation)
- [Defense Calculation](#defense-calculation)
- [Equipment Slot Mapping](#equipment-slot-mapping)

---

## DPS Calculation

### Formula

```
DPS = Weapon Base Damage / Attack Speed (seconds)
```

### Attack Speed Table

| Weapon Type | Attack Speed (seconds) | Example DPS (100 damage weapon) |
|-------------|------------------------|--------------------------------|
| Sword | 1.0 | 100.0 |
| Throwable | 1.0 | 100.0 |
| Club | 1.2 | 83.3 |
| Axe | 1.4 | 71.4 |
| Bow | 1.5 | 66.7 |
| Mace | 1.5 | 66.7 |
| Magic | 1.5 | 66.7 |
| Greatsword | 1.8 | 55.6 |
| Hammer | 2.0 | 50.0 |
| Crossbow | 2.0 | 50.0 |
| Firearm | 2.5 | 40.0 |

### Implementation

```typescript
const ATTACK_SPEEDS: Record<string, number> = {
  sword: 1.0,
  greatsword: 1.8,
  hammer: 2.0,
  mace: 1.5,
  club: 1.2,
  axe: 1.4,
  bow: 1.5,
  crossbow: 2.0,
  firearm: 2.5,
  magic: 1.5,
  throwable: 1.0,
  default: 1.0,
};

function calculateDPS(damage: number, weaponType: string): number {
  const attackSpeed = ATTACK_SPEEDS[weaponType] || ATTACK_SPEEDS.default;
  return Math.round((damage / attackSpeed) * 10) / 10;
}
```

---

## Damage Calculation

### Total Damage Formula

```
Total Damage = Weapon Damage + Sum(Bonus Damage from all other equipment)
```

### Rules

1. **Weapon slot damage** → Counts as primary damage
2. **Other slots damage** → Counts as bonus damage (some armor may have damage bonuses)

### Implementation

```typescript
function calculateTotalDamage(equipment: EquipmentLoadout): { total: number; bonus: number } {
  let weaponDamage = 0;
  let bonusDamage = 0;

  Object.entries(equipment).forEach(([slot, item]) => {
    if (item?.stats?.damage) {
      if (slot === 'weapon') {
        weaponDamage += item.stats.damage;
      } else {
        bonusDamage += item.stats.damage;
      }
    }
  });

  return {
    total: weaponDamage + bonusDamage,
    bonus: bonusDamage,
  };
}
```

---

## Defense Calculation

### Total Defense Formula

```
Total Defense = Sum(Defense value of all equipped armor pieces)
```

### Implementation

```typescript
function calculateTotalDefense(equipment: EquipmentLoadout): number {
  return Object.values(equipment)
    .filter(Boolean)
    .reduce((total, item) => total + (item?.stats?.defense || 0), 0);
}
```

---

## Equipment Slot Mapping

### Armor Subtype to Slot

| Item Subtype | Equipment Slot |
|--------------|----------------|
| chestplate | chest |
| helmet | helmet |
| legs | legs |
| boots | boots |
| cloak | cloak |
| back | back |
| offhand | offhand |

### Implementation

```typescript
const ARMOR_SLOT_MAP: Record<string, EquipmentSlot> = {
  chestplate: 'chest',
  helmet: 'helmet',
  legs: 'legs',
  boots: 'boots',
  cloak: 'cloak',
  back: 'back',
  offhand: 'offhand',
};

function getSlotForArmor(armorSubtype: string): EquipmentSlot | null {
  return ARMOR_SLOT_MAP[armorSubtype] || null;
}
```

---

## Complete Stats Calculation

### All Stats Combined

```typescript
interface CalculatedStats {
  totalDamage: number;
  totalDefense: number;
  dps: number;
  bonusHP: number;
  bonusDamage: number;
  totalDurability: number;
}

function calculateAllStats(equipment: EquipmentLoadout): CalculatedStats {
  let totalDamage = 0;
  let totalDefense = 0;
  let bonusHP = 0;
  let bonusDamage = 0;
  let totalDurability = 0;
  let weaponDPS = 0;

  Object.entries(equipment).forEach(([slot, item]) => {
    if (!item?.stats) return;

    // Damage calculation
    if (slot === 'weapon' && item.stats.damage) {
      totalDamage += item.stats.damage;
    } else if (item.stats.damage) {
      bonusDamage += item.stats.damage;
    }

    // Other stats
    if (item.stats.defense) totalDefense += item.stats.defense;
    if (item.stats.hp) bonusHP += item.stats.hp;
    if (item.stats.durability) totalDurability += item.stats.durability;
  });

  // DPS from weapon
  const weapon = equipment.weapon;
  if (weapon?.stats?.damage) {
    const attackSpeed = ATTACK_SPEEDS[weapon.subType || 'default'];
    weaponDPS = weapon.stats.damage / attackSpeed;
  }

  return {
    totalDamage: totalDamage + bonusDamage,
    totalDefense,
    dps: Math.round(weaponDPS * 10) / 10,
    bonusHP,
    bonusDamage,
    totalDurability,
  };
}
```

---

## Notes

⚠️ **Disclaimer**: These formulas are based on community research and observation. Actual in-game mechanics may differ. Attack speed values are approximations.

---

## See Also

- [README.md](README.md) - Overview and features
- [examples.md](examples.md) - Usage examples
