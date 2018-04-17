###### 这篇文档涉及了主命名空间的函数
***
### addItemInventory
```javascript
function addItemInventory(id, amount, damage);
```
* 向玩家的背包中添加任意数量的任意物品/方块
* （整数） `id`：所需物品/方块的数据值
* （整数） `amount`：所需物品/方块的数量
* （整数） `damage`：物品/方块的损害值

### bl_setMobSkin
```javascript
function setMobSkin(entity, image);
```
* 设定任意实体的图像
* 可通过 `image` 参数使用位于Minecraft PE版存档资源文件夹中的图像
* （实体） `entity`：需要改变皮肤纹理的实体
* （字符串） `image`：将作为实体皮肤的图像

### bl_spawnMob
```javascript
function bl_spawnMob(x, y, z, typeId, image);
```
* 已弃用（显示客户端信息“Nag: update to Level.spawnMob”），请使用 `Level.spawnMob` 替代
* 能生成任何Minecraft PE版中的实体，通过实体ID指定，生成于指定的x、y、z坐标
* 可通过 `image` 参数使用位于Minecraft PE版存档资源文件夹中的图像
* （数字） `x, y, z`：需要放置实体的坐标
* （整数） `typeId`：你想要生成的实体的实体ID
* （字符串） `image`：将作为实体皮肤的图像

### clientMessage
```javascript
function clientMessage(text);
```
* 在聊天中显示指定的文本
* （字符串） `text`：用于显示的文本内容

### explode
```javascript
function explode(x, y, z, radius);
```
* 引发一次爆炸，中心点位于指定的x、y、z坐标
* 爆炸的尺寸基于指定的半径
* 参数 `x` `y` `z` `radius` 接受数字
* （数字） `x, y, z`：爆炸中心的坐标
* （数字） `radius`：爆炸的半径

### getCarriedItem
```javascript
function getCarriedItem();
```
* 返回玩家当前手持物品/方块的数据值
* 不接受参数

### getLevel
```javascript
function getLevel();
```
* 无参考信息

### getPitch
```javascript
function getPitch(entity);
```
* 返回实体当前的仰角（上下旋转程度）
* 最大值与最小值分别是90与-90
* 如果不指定参数，默认指玩家实体
* （实体） `entity`：存有仰角的目标实体

### getPlayerEnt
```javascript
function getPlayerEnt();
```
* 返回玩家的原生实体ID
* 不接受参数

### getPlayerX
```javascript
function getPlayerX();
```
* 返回玩家当前的x坐标
* 不接受参数

### getPlayerY
```javascript
function getPlayerY();
```
* 返回玩家当前的y坐标
* 不接受参数

### getPlayerZ
```javascript
function getPlayerZ();
```
* 返回玩家当前的z坐标
* 不接受参数

### getTile
```javascript
function getTile(x, y, z);
```
* 返回指定坐标的方块的数据值
* （整数） `x, y, z`：需要获取方块ID的坐标

### getYaw
```javascript
function getYaw(entity);
```
* 返回实体当前的偏航角（左右旋转程度）
* 最大值与最小值均为无限
* 如果不指定参数，默认指玩家实体
* （实体） `entity`：存有偏航角的目标实体

### preventDefault
```javascript
function preventDefault();
```
* 阻止行动的默认响应的发生
* 不接受参数

### print
```javascript
function print(text);
```
* 将指定文本通过弹出的toast信息显示
* （字符串） `text`：需要在弹出的toast中显示的文本

### rideAnimal
```javascript
function rideAnimal(rider, target);
```
* 使 `rider` 骑上目标
* （实体） `rider`：骑在目标上的实体
* （实体） `target`：被骑乘者骑的实体

### setNightMode
```javascript
function setNightMode(isNight);
```
* 无参考信息

### setPosition
```javascript
function setPosition(entity, x, y, z);
```
* 将指定实体的位置设为指定的坐标
* 如果没有使用 `attackHook`，`getPlayerEnt()` 能作为实体参数使用
* （实体） `entity`：将被传送的目标实体
* （数字） `x, y, z`：实体将被传送到的坐标

### setPositionRelative
```javascript
function setPositionRelative(entity, x, y, z);
```
* 将指定实体基于当前的坐标设定相对位置
* 如果没有使用 `attackHook`，`getPlayerEnt()`应作为实体参数使用
* （实体） `entity`：将被传送的目标实体
* （数字） `x, y, z`：实体将被传送的相对坐标

### setRot
```javascript
function setRot(entity, yaw, pitch);
```
* 将指定实体的头部转角设为指定的偏航角与仰角
* 如果没有使用 `attackHook`，`getPlayerEnt()`应作为实体参数使用
* （实体） `entity`：需要修改头部转角的目标实体
* （数字） `yaw, pitch`：需求的实体偏航角与仰角

### setTile
```javascript
function setTile(x, y, z, blockId, damage);
```
* 将指定的x、y、z坐标处设为指定的方块ID
* （整数） `x, y, z`：需要改变方块的坐标
* （整数） `blockId`：方块改变后的ID
* （整数） `damage`：新方块的损害值

### setVelX
```javascript
function setVelX(entity, velocity);
```
* 设定指定实体的x轴速度
* （实体） `entity`：需要修改速度的实体
* （数字） `velocity`：实体的速度大小

### setVelY
```javascript
function setVelY(entity, velocity);
```
* 设定指定实体的y轴速度
* （实体） `entity`：需要修改速度的实体
* （数字） `velocity`：实体的速度大小

### setVelZ
```javascript
function setVelZ(entity, velocity);
```
* 设定指定实体的z轴速度
* （实体） `entity`：需要修改速度的实体
* （数字） `velocity`：实体的速度大小

### spawnCow
```javascript
function spawnCow(x, y, z, image);
```
* 在指定的x、y、z坐标生成一只牛
* 可通过 `image` 参数使用位于Minecraft PE版存档资源文件夹中的图像
* 返回生成的实体
* （数字） `x, y, z`：需要生成牛的坐标
* （字符串） `image`：牛将会使用的皮肤纹理

### spawnChicken
```javascript
function spawnChicken(x, y, z, image);
```
* 在指定的x、y、z坐标生成一只鸡
* 可通过 `image` 参数使用位于Minecraft PE版存档资源文件夹中的图像
* 返回生成的实体
* （数字） `x, y, z`：需要生成鸡的坐标
* （字符串） `image`：鸡将会使用的皮肤纹理

### spawnPigZombie
```javascript
function spawnPigZombie(x, y, z, heldItemId, image);
```
* 在指定的x、y、z坐标生成一只僵尸猪人
* `heldItemId` 参数接受一个数据值
* 可通过 `image` 参数使用位于Minecraft PE版存档资源文件夹中的图像
* 返回生成的实体
* （数字） `x, y, z`：需要生成猪人的坐标
* （数字） `heldItemId`：猪人手持物品/方块的ID
* （字符串） `image`：猪人将会使用的皮肤纹理

***

```
addItemInventory(id, amount, damage);
bl_setMobSkin(entity, skin);
bl_spawnMob(x, y, z, typeId, skin);
clientMessage(text);
explode(x, y, z, radius);
getCarriedItem();
getLevel();
getPitch(entity);
getPlayerEnt();
getPlayerX();
getPlayerY();
getPlayerZ();
getTile(x, y, z);
getYaw(entity);
preventDefault();
print(text);
rideAnimal(rider, mount);
setNightMode(isNight);
setPosition(entity, x, y, z);
setPositionRelative(entity, x, y, z);
setRot(entity, yaw, pitch);
setTile(x, y, z, id, damage);
setVelX(entity, amount);
setVelY(entity, amount);
setVelZ(entity, amount);
spawnChicken(x, y, z, skin);
spawnCow(x, y, z, skin);
spawnPigZombie(x, y, z, itemId, skin);
```
