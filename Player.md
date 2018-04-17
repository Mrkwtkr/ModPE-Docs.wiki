###### 这篇文档涉及了玩家的函数

***

### addItemCreativeInv
```javascript
function Player.addItemCreativeInv(id, count, damage);
```
* 将物品添入创造物品栏

### addItemInventory
```javascript
function Player.addItemInventory(id, count, damage);
```
* 将物品放入玩家背包中的空闲储存格

### clearInventorySlot
```javascript
function Player.clearInventorySlot(slot);
```
* 清空给定的储存格

### getArmorSlot
```javascript
function Player.getArmorSlot(slot);
```
* 返回玩家给定盔甲槽中穿戴的盔甲件的ID，参数可以为：
  - ArmorType.helmet
  - ArmorType.chestplate
  - ArmorType.leggings
  - ArmorType.boots

### getArmorSlotDamage
```javascript
function Player.getArmorSlotDamage(slot);
```

* 返回玩家给定盔甲槽中穿戴的盔甲件的ID，参数可以为：
  - ArmorType.helmet
  - ArmorType.chestplate
  - ArmorType.leggings
  - ArmorType.boots

### getCarriedItem
```javascript
function Player.getCarriedItem();
```
* 返回玩家手持物品的ID 

### getCarriedItemCount
```javascript
function Player.getCarriedItemCount();
```
* 返回玩家手持物品的数量

### getCarriedItemData
```javascript
function Player.getCarriedItemData();
```
* 返回玩家手持物品的损害值，例如一把工具的损害值或桶的内容物

### getEntity
```javascript
function Player.getEntity();
```
* 返回玩家的实体ID，可用于在 `Entity.setVelY()` 这类函数中选取玩家

### getInventorySlot
```javascript
function Player.getInventorySlot(slot);
```
* 返回给定储存格中的物品的ID（位置从0开始计算）

### getInventorySlotCount
```javascript
function Player.getInventorySlotCount(slot);
```
* 返回给定储存格中的物品的数量（位置从0开始计算）

### getInventorySlotData
```javascript
function Player.getInventorySlotData(slot);
```
* 返回给定储存格中的物品的损害值，例如一把工具的损害值或桶的内容物（位置从0开始计算）

### getName
```javascript
function Player.getName(playerName);
```
* 返回玩家的用户名

### getSelectedSlotId
```javascript
function Player.getSelectedSlotId();
```
* 返回当前选定的储存格（玩家手持物品所在的位置）

### getX
```javascript
function Player.getX();
```
* 返回玩家x坐标的浮点数，如果你想要在那里设定方块，可以用 `Math.floor(Player.getX())` 

### getY
```javascript
function Player.getY();
```
* 返回玩家y坐标的浮点数，如果你想要在那里设定方块，可以用 `Math.floor(Player.getY())` 

### getZ
```javascript
function Player.getZ();
```
* 返回玩家y坐标的浮点数，如果你想要在那里设定方块，可以用 `Math.floor(Player.getZ())` 

### isPlayer
```javascript
function Player.isPlayer(entity);
```
* 返回一个布尔值，判断当前玩家的摄像机处于玩家实体内还是其他东西的内部

### setArmorSlot
```javascript
function Player.setArmorSlot(slot, id, damage);
```
* 改变玩家在给定盔甲槽穿戴的盔甲
  * 可接受的盔甲槽参数：
    * ArmorType.boots;
    * ArmorType.chestplate;
    * ArmorType.helmet;
    * ArmorType.leggings;


***

### setInventorySlot
```javascript
function Player.setInventorySlot(slot, itemId, count, damage)
```
* 设定玩家指定物品槽的内容物

举例：
```javascript
Player.setInventorySlot(Player.getSelectedSlotId(), 256 /* iron shovel */, 1, 0);
```

### enchant
```javascript
function Player.enchant(slot, enchantment, level)
```
* 尝试给 `slot` 中的物品添加一个附魔，如果附魔添加成功返回true，若附魔与槽中的物品冲突则返回false

举例：
```javascript
if (Player.enchant(Player.getSelectedSlotId(), Enchantment.EFFICIENCY, 1)) {
    clientMessage("Added Efficiency:1 enchantment to currently held item");
} else {
    clientMessage("Failed to add Efficiency:1 enchantment. You can only apply Efficiency to shovels.");
}
```

附魔列表：

* Enchantment.PROTECTION
* Enchantment.FIRE_PROTECTION
* Enchantment.FEATHER_FALLING
* Enchantment.BLAST_PROTECTION
* Enchantment.PROJECTILE_PROTECTION
* Enchantment.THORNS
* Enchantment.RESPIRATION
* Enchantment.AQUA_AFFINITY
* Enchantment.DEPTH_STRIDER
* Enchantment.SHARPNESS
* Enchantment.SMITE
* Enchantment.BANE_OF_ARTHROPODS
* Enchantment.KNOCKBACK
* Enchantment.FIRE_ASPECT
* Enchantment.LOOTING
* Enchantment.EFFICIENCY
* Enchantment.SILK_TOUCH
* Enchantment.UNBREAKING
* Enchantment.FORTUNE
* Enchantment.POWER
* Enchantment.PUNCH
* Enchantment.FLAME
* Enchantment.INFINITY
* Enchantment.LUCK_OF_THE_SEA
* Enchantment.LURE

### getEnchantments
```javascript
function Player.getEnchantments(slot)
```
* 返回槽中物品持有的附魔的数组，如果该位置没有物品则返回null
* 每项包含两个属性：类型（等于 `Enchantment.*` 常量中的一个）和等级（附魔的等级）

举例：
```javascript
var enchants = Player.getEnchantments(Player.getSelectedSlotId());
if (enchants == null) {
    clientMessage("Hey, you're not holding anything!");
} else {
    for (var i = 0; i < enchants.length; i++) {
        if (enchants[i].type == Enchantment.FIRE_ASPECT && enchants[i].level == 1) {
            clientMessage("You're holding something with fire aspect level 1");
        }
    }
}
```
### setHealth
```javascript
function Player.setHealth(health);
```
* 改变玩家的生命值
* 设定时以半颗心计算
* 20代表满血，0代表死亡
* 只接受整数
* 也接受大于20的值




### getItemCustomName
```javascript
function Player.getItemCustomName(slot)
```
* 返回玩家物品栏中指定槽位的物品的自定义名称，若该物品不存在自定义名称则返回null

举例：

```javascript
clientMessage(Player.getItemCustomName(Player.getSelectedSlotId());
```

### setItemCustomName
```javascript
function Player.setItemCustomName(slot, name)
```
* 为玩家物品栏中指定槽位的物品设定一个自定义名称

举例：
```javascript
Player.setItemCustomItem(Player.getSelectedSlotId(), "Ultimate Sword of Ultimate Destiny");
```

```
Player.addItemCreativeInv(id, count, damage);
Player.addItemInventory(id, count, damage);
Player.clearInventorySlot(slot);

Player.getArmorSlot(slot);
Player.getArmorSlotDamage(slot);
Player.getCarriedItem();
Player.getCarriedItemCount();
Player.getCarriedItemData();
Player.getInventorySlot(slot);
Player.getInventorySlotCount(slot);
Player.getInventorySlotData(slot);
Player.getName(playerName);
Player.getSelectedSlotId();
Player.getX();
Player.getY();
Player.getZ();
Player.isPlayer(entity);
Player.setArmorSlot(slot, id, damage);
```
