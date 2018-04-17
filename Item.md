### addShapedRecipe
```js
function Item.addShapedRecipe(id, count, damage, [topSquare, middleSquare, bottomSquare], [letter, itemId, itemDamage,...])
```
- 添加一个**有序**合成配方
- 如果你需要指定形状的合成配方，可使用该函数
- `id`：配方的产物
- `count`：配方产物的数量
- `damage`：配方产物的损害值
- `[top, middle, bottom]`：合成栏中的各行，填入你在 `key` 中指定的字母
- `[letter, id, damage, ...]`：键的序列
举例：
```js
Item.addShapedRecipe(1, 64, 0, [
  " x ",
  "x x",
  " x "
], ["x", 2, 0])
```
这里添加的配方是4个草方块在合成栏中摆成菱形，得到64个石头。
即便你觉得这看起来很蠢，但游戏中确实是这么实现合成的，因此如果你通过addon添加配方，也必须按照同样的方法，但稍有不同（那部分暂且不在本文阐述）
无论如何，三个包含字母“X”的字符串就像地图一样，它们表明了方块应处于的位置。但 `"x"` 又指什么？到这里，游戏就会转向参数 `key` ，也就是最后的一项。根据键的内容， `"x"` 指草方块，损害值为0。那么如果你想要用更多的字母又该如何？  
你就会需要这样使用：
```js
["x", 2, 0, "z", 1, 0, /* 某物品的ID, 物品的数量, 物品的损害值 */]
```

### addCraftRecipe
```js
function Item.addCraftRecipe(id, count, damage, ingredients);
```
- 添加一个合成配方
- `id`：配方产物的ID
- `count`：产物的数量
- `damage`：产物的损害值
- `ingredients`：配方本身（`[inputid, inputcount, inputdamage, ...]`）


举例：
```js
Item.addCraftRecipe(256 /* 铁锹的ID */, 1 /* 数量为一个 */, 0 /* 损害值为0 */, [1, 1]); //用石头合成一个铁锹 ;)
```
原料定义太复杂了？简单解释一下，你需要通过下面的形式有序地指定，重复这种序列可以定义更多的物品
```js
[id, count, damage]
```
如果配方需要一个石头，你可以这么写：
```js
[1, 1, 0]
```
但如果配方需要一个石头和一把铁锹，你就需要这么写：
```js
[1 /* 石头的ID */, 1 /* 我们需要的数量 */, 0 /* 石头不存在损害值 */, 256 /* 物品的ID(shovel) */, 1 /* 需要的数量 */, 0 /* 损害值 */]
```

### addFurnaceRecipe
```js
function Item.addFurnaceRecipe(inputId, outputId, outputDamage);
```
- 创建一个熔炉配方
- `inputId`：我们放入的东西
- `outputId`：我们获得的东西
- `outputDamage`：烧制产物的损害值

### getName
```js
function Item.getName(id, damage, raw);
```
* 无参考信息

### setCategory
```js
function Item.setCategory(id, category, whatever);
```
* 改变物品在创造物品栏中的分类
* 接受分类参数

```
ItemCategory.DECORATION;
ItemCategory.FOOD;
ItemCategory.INTERNAL;
ItemCategory.MATERIAL;
ItemCategory.TOOL;
```

### setMaxDamage
```js
function Item.setMaxDamage(id, maxDamage);
```
* 无参考信息

***

### setEnchantType
```js
function Item.setEnchantType(id, type, value)
```
* 允许自定义物品在附魔台中被附魔
* `id`：物品ID
* `type`：支持的附魔类型，可在 `EnchantType.*` 常量中选择其一
* `value`：附魔的价值高低，通常为1（负值或0会禁用附魔）
* 注意：仅对自定义物品和方块有效

附魔类型列表：

* EnchantType.weapon
* EnchantType.bow
* EnchantType.hoe
* EnchantType.shears
* EnchantType.flintAndSteel
* EnchantType.axe
* EnchantType.pickaxe
* EnchantType.shovel
* EnchantType.fishingRod
* EnchantType.book

举例：
```js
Item.setEnchantType(1200, EnchantType.weapon, 1);
```

```
Item.addCraftRecipe(id, count, damage, ingredients);
Item.addFurnaceRecipe(inputId, outputId, outputDamage);
Item.getName(id, damage, raw);
Item.setCategory(id, category, whatever);
Item.setMaxDamage(id, maxDamage);
```
