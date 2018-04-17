###### 此篇文档涉及了世界(Level)的函数

***

### destroyBlock
```javascript
function Level.destroyBlock(x, y, z, shouldDrop);
```
* 像玩家一样破坏一个方块

### dropItem
```javascript
function Level.dropItem(x, y, z, range, id, count, damage);
```
* 将物品丢在地上，你可以设定一个随机出现的范围（0代表在精确的坐标生成）

### explode
```javascript
function Level.explode(x, y, z, radius);
```
* 在给定坐标触发一次TNT爆炸，标准的半径是5

### getAddress
```javascript
function Level.getAddress();
```
* ???

### getBrightness
```javascript
function Level.getBrightness(x, y, z);
```
* 返回世界中指定区域的亮度

### getChestSlot
```javascript
function Level.getChestSlot(x, y, z, slot);
```
* 返回一个箱子储存格中的物品的ID

### getChestSlotCount
```javascript
function Level.getChestSlotCount(x, y, z, slot);
```
* 返回一个箱子储存格中的物品的数量

### getChestSlotData
```javascript
function Level.getChestSlotData(x, y, z, slot);
```
* 返回一个箱子储存格中的物品的损害值

### getData
```javascript
function Level.getData(x, y, z);
```
* 返回世界中一个方块的损害值

### getFurnaceSlot
```javascript
function Level.getFurnaceSlot(x, y, z, slot);
```
* 返回一个熔炉中的物品的ID

###getFurnaceSlotCount
```javascript
function Level.getFurnaceSlotCount(x, y, z, slot);
```
* 返回一个熔炉中的物品的数量

### getFurnaceSlotData
```javascript
function Level.getFurnaceSlotData(x, y, z, slot);
```
* 返回一个熔炉中的物品的损害值

### getGameMode
```javascript
function Level.getGameMode();
```
* 返回世界的游戏模式，1代表创造，0代表生存

### getSignText
```javascript
function Level.getSignText(x, y, z, line);
```
* 改变一个木牌的文本

### getTile
```javascript
function Level.getTile(x, y, z);
```
* 返回给定坐标的方块的ID

### getTime
```javascript
function Level.getTime();
```
* 返回当前游戏的时间（数字）

### getWorldDir
```javascript
function Level.getWorldDir();
```
* 返回当前世界储存的文件夹路径 

### getWorldName
```javascript
function Level.getWorldName();
```
* 返回当前世界名称的字符串

### playSound
```javascript
function Level.playSound(x, y, z, sound, volume, pitch);
```
* 在游戏中播放一段音效，如物品破损或是动物的叫声

### playSoundEnt
```javascript
function Level.playSoundEnt(entity, sound, volume, pitch);
```
* 在一个实体的位置播放一段音效，且音量会随着玩家接近或远离实体而改变

### setChestSlot
```javascript
function Level.setChestSlot(x, y, z, slot, id, damage, count);
```
* 改变一个箱子中给定储存格的内容物，位置从0开始计算

### setFurnaceSlot
```javascript
function Level.setFurnaceSlot(x, y, z, slot, id, damage, count);
```
* 类似 `setChestSlot` 但作用于熔炉

### setGameMode
```javascript
function Level.function(gamemode);
```
* 改变玩家的游戏模式（0代表生存，1代表创造）

### setNightMode
```javascript
function Level.setNightMode(isNight);
```
* 将游戏时间设为夜晚（1代表夜晚，0代表白天）

### setSignText
```javascript
function Level.setSignText(x, y, z, line, text);
```
* 改变一个木牌的文本，请使用 `line` 参数而不是`\n` 

### setSpawn
```javascript
function Level.setSpawn(x, y, z);
```
* 像床那样设定玩家的重生位置

### setTile
```javascript
function Level.setTile(x, y, z, id, damage);
```
* 使用指定的ID和数据在给定坐标放置一个方块

### setTime
```javascript
function Level.setTime(time);
```
* 设定游戏时间

### spawnChicken
```javascript
function Level.spawnChicken(x, y, z, skin);
```
* 生成一只鸡，皮肤参数可选

### spawnCow
```javascript
function Level.spawnCow(x, y, z, skin);
```
* 生成一只牛，皮肤参数可选

### spawnMob
```javascript
function Level.spawnMob(x, y, z, typeId, skin);
```
* 生成一个Mob（基本上就是非固体方块的任何东西，包括投射物与点燃的TNT）

***

```
Level.destroyBlock(x, y, z, shouldDrop);
Level.dropItem(x, y, z, range, id, count, damage);
Level.explode(x, y, z, radius);
Level.getAddress();
Level.getBrightness(x, y, z);
Level.getChestSlot(x, y, z, slot);
Level.getChestSlotCount(x, y, z, slot);
Level.getChestSlotData(x, y, z, slot);
Level.getData(x, y, z);
Level.getFurnaceSlot(x, y, z, slot);
Level.getFurnaceSlotCount(x, y, z, slot);
Level.getFurnaceSlotData(x, y, z, slot);
Level.getGameMode();
Level.getSignText(x, y, z, line);
Level.getTile(x, y, z);
Level.getTime();
Level.getWorldDir();
Level.getWorldName();
Level.playSound(x, y, z, sound, volume, pitch);
Level.playSoundEnt(entity, sound, volume, pitch);
Level.setChestSlot(x, y, z, slot, id, damage, count);
Level.setFurnaceSlot(x, y, z, slot, id, damage, count);
Level.setGameMode(gamemode);
Level.setNightMode(isNight);
Level.setSignText(x, y, z, line, text);
Level.setSpawn(x, y, z);
Level.setTile(x, y, z, id, damage);
Level.setTime(time);
Level.spawnChicken(x, y, z, skin);
Level.spawnCow(x, y, z, skin);
Level.spawnMob(x, y, z, typeId, skin);
```
