[Карта курса](../README.md) / [Уроки модуля](../04-plants/README.md)

# Практикум 4. Огород кристаллов

Семена ставят растение на грядку. Незрелое растение возвращает семена, зрелое даёт ещё и кристалл. Для повторяемости сначала используем вид стандартной пшеницы и шанс компоста 100 %. Это ссылки на штатные модели, свои изображения можно добавить после проверки механики.

В [основе проекта](base.md) добавь одну строку в конструктор Iskra, перед `BLOCKS.register(bus);`. Новые файлы ниже указаны от корня проекта.

```java
Garden.register(bus);
```

#### `src/main/java/dev/iskra/Garden.java`

```java
package dev.iskra;

import com.mojang.serialization.MapCodec;
import net.minecraft.world.item.Item;
import net.minecraft.world.item.ItemNameBlockItem;
import net.minecraft.world.level.ItemLike;
import net.minecraft.world.level.block.Blocks;
import net.minecraft.world.level.block.CropBlock;
import net.minecraft.world.level.block.state.BlockBehaviour;
import net.neoforged.bus.api.IEventBus;
import net.neoforged.neoforge.registries.DeferredItem;

final class Garden {
    private static DeferredItem<ItemNameBlockItem> seeds;

    static void register(IEventBus bus) {
        var crop = Iskra.BLOCKS.register("bloom", () ->
                new Bloom(BlockBehaviour.Properties.ofFullCopy(Blocks.WHEAT)));
        seeds = Iskra.ITEMS.register("seeds", () ->
                new ItemNameBlockItem(crop.get(), new Item.Properties()));
    }

    static final class Bloom extends CropBlock {
        static final MapCodec<Bloom> TYPE = simpleCodec(Bloom::new);
        Bloom(Properties props) { super(props); }
        @Override public MapCodec<Bloom> codec() { return TYPE; }
        @Override protected ItemLike getBaseSeedId() { return seeds.get(); }
    }
}
```

#### `src/main/resources/assets/iskra/models/item/seeds.json`

```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "minecraft:item/wheat_seeds"
  }
}
```

#### `src/main/resources/assets/iskra/blockstates/bloom.json`

```json
{
  "variants": {
    "age=0": {
      "model": "minecraft:block/wheat_stage0"
    },
    "age=1": {
      "model": "minecraft:block/wheat_stage1"
    },
    "age=2": {
      "model": "minecraft:block/wheat_stage2"
    },
    "age=3": {
      "model": "minecraft:block/wheat_stage3"
    },
    "age=4": {
      "model": "minecraft:block/wheat_stage4"
    },
    "age=5": {
      "model": "minecraft:block/wheat_stage5"
    },
    "age=6": {
      "model": "minecraft:block/wheat_stage6"
    },
    "age=7": {
      "model": "minecraft:block/wheat_stage7"
    }
  }
}
```

#### `src/main/resources/data/iskra/loot_table/blocks/bloom.json`

```json
{
  "type": "minecraft:block",
  "pools": [
    {
      "rolls": 1,
      "entries": [
        {
          "type": "minecraft:item",
          "name": "iskra:seeds"
        }
      ]
    },
    {
      "rolls": 1,
      "conditions": [
        {
          "condition": "minecraft:block_state_property",
          "block": "iskra:bloom",
          "properties": {
            "age": "7"
          }
        }
      ],
      "entries": [
        {
          "type": "minecraft:item",
          "name": "iskra:crystal"
        }
      ]
    }
  ]
}
```

#### `src/main/resources/data/neoforge/data_maps/item/compostables.json`

```json
{
  "values": {
    "iskra:seeds": {
      "chance": 1
    }
  }
}
```

Выдай `/give @s iskra:seeds 10`. Подготовь две освещённые грядки рядом с водой. Посади два семени, одно растение доведи костной мукой до возраста 7. Перейди в выживание и собери оба. Ожидай два возвращённых семени и один кристалл. Зафиксируй исходный запас, чтобы не принять оставшиеся восемь за добычу.

**Задача на баланс.** Зрелое растение должно давать два семени суммарно. Добавь к pools ещё один пул с тем же условием возраста 7 и записью семян. Тогда для одного нового растения хватит посадочного материала, а одно семя можно отправить в компост. Уменьши chance до 0.3 после первого теста. Проверь дважды на разных грядках.

---

[К оглавлению модуля](../04-plants/README.md) · [Проверка проекта](../guide/final.md) · [Помощь](../guide/help.md)
