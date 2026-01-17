# Hytale Equipment Calculator

A comprehensive equipment calculator for Hytale players. Plan your loadout, compare builds, and optimize your character stats.

[![Online Demo](https://img.shields.io/badge/Demo-Online-blue?style=for-the-badge)](https://hytalecalculators.net/calculator?utm_source=github&utm_medium=readme&utm_campaign=calculator_repo)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

[English](#english) | [中文](#中文)

---

## English

### Features

- **Equipment Loadout Builder** - Equip weapons, armor, and accessories in 8 slots
- **Real-time Stats Calculation** - See total damage, defense, HP, DPS instantly
- **Save & Load Loadouts** - Store your favorite builds locally
- **Share Builds** - Share loadout via URL with friends
- **Compare Loadouts** - Side-by-side comparison of different builds

### Equipment Slots

| Slot | Description |
|------|-------------|
| Main Weapon | Swords, bows, staffs, etc. |
| Off-hand | Shields, secondary weapons |
| Helmet | Head protection |
| Chestplate | Body armor |
| Leggings | Leg protection |
| Boots | Foot protection |
| Cloak | Back equipment |
| Back | Additional back slot |

### Calculation Formulas

#### Total Damage
```
Total Damage = Weapon Damage + Bonus Damage (from armor/accessories)
```

#### DPS (Damage Per Second)
```
DPS = Weapon Damage / Attack Speed

Attack Speed by Weapon Type:
- Sword: 1.0s
- Greatsword: 1.8s
- Hammer: 2.0s
- Mace: 1.5s
- Club: 1.2s
- Axe: 1.4s
- Bow: 1.5s
- Crossbow: 2.0s
- Firearm: 2.5s
- Magic: 1.5s
- Throwable: 1.0s
```

#### Total Defense
```
Total Defense = Sum of all equipped armor defense values
```

#### Bonus HP
```
Bonus HP = Sum of all HP bonuses from equipment
```

### Item Rarity System

| Rarity | Color |
|--------|-------|
| Common | Gray |
| Uncommon | Green |
| Rare | Blue |
| Epic | Purple |
| Legendary | Orange |

### Data Types

```typescript
// Equipment Slots
type EquipmentSlot =
  | 'weapon' | 'offhand' | 'helmet' | 'chest'
  | 'legs' | 'boots' | 'cloak' | 'back';

// Item Stats
interface ItemStats {
  damage?: number;
  defense?: number;
  durability?: number;
  heal?: number;
  hp?: number;
}

// Calculated Stats Output
interface CalculatedStats {
  totalDamage: number;
  totalDefense: number;
  dps: number;
  bonusHP: number;
  bonusDamage: number;
  totalDurability: number;
}
```

### Usage Example

1. Visit the [online calculator](https://hytalecalculators.net/calculator?utm_source=github&utm_medium=readme&utm_campaign=calculator_repo)
2. Click on any equipment slot to open the item picker
3. Search or browse available items
4. Equip items and see stats update in real-time
5. Save your loadout or share it via URL

### Try It Online

**[Open Equipment Calculator](https://hytalecalculators.net/calculator?utm_source=github&utm_medium=readme&utm_campaign=calculator_repo)**

---

## 中文

### 功能特点

- **装备配装器** - 在8个槽位中装备武器、护甲和配件
- **实时属性计算** - 即时查看总伤害、防御、生命值、DPS
- **保存/加载配装** - 本地存储你的最爱配装方案
- **分享配装** - 通过URL与朋友分享配装
- **配装对比** - 并排对比不同配装方案

### 装备槽位

| 槽位 | 说明 |
|------|------|
| 主武器 | 剑、弓、法杖等 |
| 副手 | 盾牌、副武器 |
| 头盔 | 头部防护 |
| 胸甲 | 身体护甲 |
| 护腿 | 腿部防护 |
| 靴子 | 足部防护 |
| 披风 | 背部装备 |
| 背部 | 额外背部槽位 |

### 计算公式

#### 总伤害
```
总伤害 = 武器伤害 + 额外伤害（来自护甲/配件）
```

#### DPS（每秒伤害）
```
DPS = 武器伤害 / 攻击速度

各武器类型攻击速度：
- 剑: 1.0秒
- 巨剑: 1.8秒
- 锤: 2.0秒
- 钉头锤: 1.5秒
- 棍棒: 1.2秒
- 斧: 1.4秒
- 弓: 1.5秒
- 弩: 2.0秒
- 火器: 2.5秒
- 魔法: 1.5秒
- 投掷物: 1.0秒
```

#### 总防御
```
总防御 = 所有已装备护甲的防御值之和
```

#### 额外生命值
```
额外HP = 所有装备的HP加成之和
```

### 物品稀有度系统

| 稀有度 | 颜色 |
|--------|------|
| 普通 (Common) | 灰色 |
| 非凡 (Uncommon) | 绿色 |
| 稀有 (Rare) | 蓝色 |
| 史诗 (Epic) | 紫色 |
| 传说 (Legendary) | 橙色 |

### 在线使用

**[打开装备计算器](https://hytalecalculators.net/calculator?utm_source=github&utm_medium=readme&utm_campaign=calculator_repo)**

---

## Data Source

Item data is sourced from:
- [HytaleDatabase](https://hytaledatabase.com)
- Community contributions

All data is for reference only. Actual in-game values may differ.

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

1. Fork this repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Related Resources

- [Hytale Official Website](https://hytale.com)
- [Hytale Wiki](https://hytale.fandom.com)
- [Full Database & Tools](https://hytalecalculators.net?utm_source=github&utm_medium=readme&utm_campaign=calculator_repo)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Disclaimer

This is a fan-made tool. We are not affiliated with Hypixel Studios. All game content and assets belong to their respective owners.

---

Made with love by the Hytale community
