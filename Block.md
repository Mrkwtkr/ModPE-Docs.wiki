### defineBlock
```js
function Block.defineBlock(blockId, name, textureName, materialSourceId, opaque, renderType);
```
- `blockId`：新方块的ID
- `name`：方块的名称
- `textureName`：纹理的名称，或纹理矩阵
纹理矩阵示例：
```js
[["bottom texture name", subID],["top texture name", subID],["south texture name", subID],["north texture name", subID], ["west texture name", subID], ["east texture name", subID]]
```
[纹理名称与对应的 `subID`](http://zhuoweizhang.net/mcpetexturenames/)
- `materialSourceId`: **已损坏** 使用特定方块的材质作为此方块的材质
- `opaque`：是否不透明？
- `renderType`：渲染类型

### setColor
```js
function Block.setColor(blockId, colors);
```
- 设定一个方块的色彩

### setDestroyTime
```js
function Block.setDestroyTime(blockId, amount);
```
- 设定破坏该方块所需的时间，值越小速度越快

### setExplosionResistance
```js
function Block.setExplosionResistance(blockId, amount);
```
- 设定爆炸抗性

### setLightLevel
```js
function Block.setLightLevel(blockId, level);
```
- 设定该方块发光的亮度

### setRenderLayer
```js
function Block.setRenderLayer(blockId, renderLayer);
```
- 设定该方块渲染的所在层

### setShape
```js
function Block.setShape(blockId, v1, v2, v3, v4, v5, v6);
```
- 设定一个方块的形状

***

```
Block.defineBlock(blockId, name, textureNames materialSourceId, opaque, renderType);
Block.setColor(blockId, colors);
Block.setDestroyTime(blockId, amount);
Block.setExplosionResistance(blockId, amount);
Block.setLightLevel(blockId, level);
Block.setRenderLayer(blockId, renderLayer);
Block.setShape(blockId, v1, v2, v3, v4, v5, v6);
```
