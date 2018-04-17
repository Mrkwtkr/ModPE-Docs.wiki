###### 这篇文档涉及了ModPE中的函数

***

### joinServer
```javascript
function ModPE.joinServer(serverAddress, port);
```
* （字符串） `serverAddress`：需要连接的服务器IP
* （整数） `port`：服务器的端口
* 已弃用（显示信息“Nag: update to Server.joinServer”），请使用`Server.joinServer`替代

### langEdit
```javascript
function ModPE.langEdit(key, value);
```
* 无参考信息

### leaveGame
```javascript
function ModPE.leaveGame();
```
* 退出到标题页面
* 在调用此函数后一刻(tick)会停止执行脚本
* 不接受参数

### log
```javascript
function ModPE.log(str);
```
* （字符串） `str`：将此文本写入安卓日志中
* 将指定的文本写入安卓日志，命名为“MCPELauncherLog”
* 此日志能被应用读取，如 [CatLog](https://www.google.co.uk/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0CDEQFjAA&url=https%3A%2F%2Fplay.google.com%2Fstore%2Fapps%2Fdetails%3Fid%3Dcom.nolanlawson.logcat&ei=oC2EU6e-A8a0PPmXgZgL&usg=AFQjCNGZ3_dD8mrfwZ5XAJr3j5FRyrbsew&sig2=TOM4NBjsUjCK2Tt6giMBmA)

### overrideTexture
```javascript
function ModPE.overrideTexture(url, textureName);
```
* （字符串） `textureName`：将要覆盖的纹理名称
* （字符串） `url`：图像的URL

### readData
```javascript
function ModPE.readData(name);
```
* （字符串） `name`：需要访问的数据名称
* 返回通过 `ModPE.saveData` 储存的值
* 仅读取由同名脚本储存的数据

### removeData
```javascript
function ModPE.removeData(name);
```
* （字符串） `name`：需要删除的数据名称
* 删除通过 `ModPE.saveData` 储存的值
* 仅删除由同名脚本储存的数据

### resetImages
```javascript
function ModPE.resetImages();
```
* 将全部纹理重置为当前材质包中的默认纹理
* 不接受参数

### saveData
```javascript
function ModPE.saveData(name, value);
```
* （字符串） `name`：将被储存的数据名称
* （字符串） `value`：将被储存的数据
* 可储存任何字符串
* 即使离开世界或退出方块启动器也会保持数据的存储

### selectLevel
```javascript
function ModPE.selectLevel(levelDir, levelName, levelSeed, gamemode);
```
* 无参考信息

### setCamera
```javascript
function ModPE.setCamera(entityId);
```
* 无参考信息

### setFoodItem
```javascript
function ModPE.setFoodItem(id, iconName, iconSubindex, halfHearts, name, maxStack);
```
* （整数） `id`: 新物品的ID
* （字符串） `iconName`：需求的图标名称
* （整数） `haldHearts`：食用后回复多少颗半心
* （整数） `iconSubindex`： ---未知---
* （字符串） `name`：新物品的名称
* （整数） `maxStack`：新物品的最大堆叠数量
* 创建拥有自定义纹理和自定义名称的可食用新物品
* `iconName` 参数基于MCPE的纹理名称
* 纹理可在MCPE资源中的 `items_opaque.png` 找到

### setGameSpeed
```javascript
function ModPE.setGameSpeed(ticksPerSecond);
```
* （整数） `ticksPerSecond`：需求的游戏速度，以刻(tick)计
* 改变当前世界以及所有已载入脚本的速度
* 默认为20，增加数值会加速游戏中的各种东西
* 使用此函数会减少 `modTick` 执行代码的占用时间

### setItem
```javascript
function ModPE.setItem(id, iconName, iconSubindex, name, maxStack);
```
* （整数） `id`：新物品的ID
* （字符串） `iconName`：需求的图标名称
* （整数） `iconSubindex`： ---未知---
* （字符串） `name`：新物品的名称
* （整数） `maxStack`：新物品的最大堆叠数量
* 创建拥有自定义纹理和自定义名称的新物品
* `iconName` 参数基于MCPE的纹理名称
* 纹理可在MCPE资源中的 `items_opaque.png` 找到

### setItems
```javascript
function ModPE.setItems(url);
```
* （字符串） `url`：将物品的纹理改为指定URL的图像

### setTerrain
```javascript
function ModPE.setTerrain(url);
```
* （字符串） `url`：将所有地形方块的纹理改为指定URL的图像

### showTipMessage
```javascript
function ModPE.showTipMessage(text);
```
* （字符串） `text`：需要显示的文本
* 在工具栏(hotbar)上方显示文本
* 此文本最终会消失，除非持续执行

### takeScreenshot
```javascript
function ModPE.takeScreenshot(fileName);
```
* （字符串） `fileName`：截图保存的名称
* 使用方块启动器的截图特性，截取屏幕画面


### getLanguage
```javascript
function ModPE.getLanguage();
```
* 返回游戏当前所用的语言


```
ModPE.joinServer(serverAddress, port);
ModPE.langEdit(key, value);
ModPE.leaveGame();
ModPE.log(str);
ModPE.overrideTexture(url, textureName);
ModPE.readData(name);
ModPE.removeData(name);
ModPE.resetImages();
ModPE.saveData(name, value);
ModPE.selectLevel(levelDir, levelName, levelSeed, gamemode);
ModPE.setCamera(entityId);
ModPE.setFoodItem(id, iconName, iconSubindex, halfHearts, name, maxStack);
ModPE.setGameSpeed(ticksPerSecond);
ModPE.setGuiBlocks(url);
ModPE.setItem(id, iconName, iconSubindex, name, maxStack);
ModPE.setItems(url);
ModPE.setTerrain(url);
ModPE.showTipMessage(text);
ModPE.takeScreenshot(fileName);
```