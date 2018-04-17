###### 这篇文档涉及了实体的函数

***

### getAll
```javascript
function Entity.getAll();
```
* 无参考信息

### getAnimalAge
```javascript
function Entity.getAnimalAge(entity);
```
* 无参考信息

### getEntityTypeId
```javascript
function Entity.getEntityTypeId(entity);
```
* 无参考信息

### getHealth
```javascript
function Entity.getHealth(entity);
```
* 无参考信息

### getMobSkin
```javascript
function Entity.getMobSkin(entity);
```
* 无参考信息

### getNameTag
```javascript
function Entity.getNameTag(entity);
```
* 无参考信息

### getPitch
```javascript
function Entity.getPitch(entity);
```
* 无参考信息

### getRenderType
```javascript
function Entity.getRenderType(entity);
```
* 无参考信息

### getRider
```javascript
function Entity.getRider(entity);
```
* 无参考信息

### getVelX
```javascript
function Entity.getVelX(entity);
```
* 无参考信息

### getVelY
```javascript
function Entity.getVelY(entity);
```
* 无参考信息

### getVelZ
```javascript
function Entity.getVelZ(entity);
```
* 无参考信息

### getX
```javascript
function Entity.getX(entity);
```
* 无参考信息

### getY
```javascript
function Entity.getY(entity);
```
* 无参考信息

### getYaw
```javascript
function Entity.getYaw(entity);
```
* 无参考信息

### getZ
```javascript
function Entity.getZ(entity);
```
* 无参考信息

### remove
```javascript
function Entity.remove(entity);
```
* 无参考信息

### rideAnimal
```javascript
function Entity.rideAnimal(rider, mount);
```
* 无参考信息

### setAnimalAge
```javascript
function Entity.setAnimalAge(entity, age);
```
* 无参考信息

### setCarriedItem
```javascript
function Entity.setCarriedItem(entity, id, count, damage);
```
* 无参考信息

### setFireTicks
```javascript
function Entity.setFireTicks(entity, howLong);
```
* 无参考信息

### setHealth
```javascript
function Entity.setHealth(entity, health);
```
* 无参考信息

### setMobSkin
```javascript
function Entity.setMobSkin(entity, skin);
```
* 无参考信息

### setNameTag
```javascript
function Entity.setNameTag(entity, name);
```
* 无参考信息

### setPosition
```javascript
function Entity.setPosition(entity, x, y, z);
```
* 无参考信息

### setPositionRelative
```javascript
function Entity.setPositionRelative(entity, x, y, z);
```
* 无参考信息

### setRenderType
```javascript
function Entity.setRenderType(entity, renderType);
```
* 无参考信息

### setRot
```javascript
function Entity.setRot(entity, yaw, pitch);
```
* 无参考信息

### setSneaking
```javascript
function Entity.setSneaking(entity, isSneaking);
```
* 无参考信息

### setVelX
```javascript
function Entity.setVelX(entity, amount);
```
* 改变一个实体的X轴速度，负值代表反方向

### setVelY
```javascript
function Entity.setVelY(entity, amount);
```
* 改变一个实体在Y轴的速度，这意味着让它们跳离或摔到地面

### setVelZ
```javascript
function Entity.setVelZ(entity, amount);

```
* 改变一个实体的Z轴速度，负值代表反方向

### spawnMob
```javascript
function Entity.spawnMob(x, y, z, typeId, skin);
```
* 无参考信息

***

### setExtraData
```javascript
function Entity.setExtraData(entity, key, value)
```
* 为该实体储存额外的数据
* `key`：数据的名称，形式必须是 “你的名字.模组名称.数据名称”，比如 “zhuowei.swagmod.swaglevel”
* `value`：数据的值，可以是任何字符串

举例：
```javascript
var cow = spawnMob(x, y, z, EntityType.COW);
Entity.setExtraData(cow, "zhuowei.swagmod.swaglevel", "toomuchswag");
```

### getExtraData
```javascript
function Entity.getExtraData(entity, key)
```
* 获取该实体的额外数据
* `key`：你在 `setExtraData` 中使用的键

举例：
```javascript
function attackHook(attacker, victim) {
  if (Entity.getExtraData(victim, "zhuowei.swagmod.swaglevel") == "toomuchswag")) {
    clientMessage("this entity has too much swag");
  }
}
```

```
Entity.getAll();
Entity.getAnimalAge(entity);
Entity.getEntityTypeId(entity);
Entity.getHealth(entity);
Entity.getMobSkin(entity);
Entity.getNameTag(entity);
Entity.getPitch(entity);
Entity.getRenderType(entity);
Entity.getRider(entity);
Entity.getRiding(entity);
Entity.getVelX(entity);
Entity.getVelY(entity);
Entity.getVelZ(entity);
Entity.getX(entity);
Entity.getY(entity);
Entity.getYaw(entity);
Entity.getZ(entity);
Entity.remove(entity);
Entity.rideAnimal(rider, mount);
Entity.setAnimalAge(entity, age);
Entity.setCarriedItem(entity, id, count, damage);
Entity.setFireTicks(entity, howLong);
Entity.setHealth(entity, health);
Entity.setMobSkin(entity, skin);
Entity.setNameTag(entity, name);
Entity.setPosition(entity, x, y, z);
Entity.setPositionRelative(entity, x, y, z);
Entity.setRenderType(entity, renderType);
Entity.setRot(entity, yaw, pitch);
Entity.setSneaking(entity, isSneaking);
Entity.setVelX(entity, amount);
Entity.setVelY(entity, amount);
Entity.setVelZ(entity, amount);
Entity.spawnMob(x, y, z, typeId, skin);
```
