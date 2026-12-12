[Карта курса](../README.md) / [Уроки модуля](../01-base/README.md)

# Практикум 1. Собери «Искру» с чистого листа

**Цель** — в отдельном мире изготовить из аметиста и светопыли кристаллы, сложить из них блок и добыть его обратно. Начни с проверки шаблона в [уроке 1.02](../01-base/02.md). Это точная контрольная точка для всей оставшейся книги.

## 1. Подготовь основу

Открой папку с `gradlew.bat` из [зафиксированной копии MDK](https://github.com/NeoForgeMDKs/MDK-1.21.1-ModDevGradle/archive/6440947d1b46d8eab8a29258ab3be4d3bbf43caf.zip). Сохрани вне проекта копию чистого шаблона. Закрой запущенный тестовый клиент. Пример рассчитан на `Minecraft 1.21.1`, `NeoForge 21.1.268`, `ModDevGradle 2.0.150`, `Gradle 9.2.1`, `JDK 21`.

В `gradle.properties` **замени** значения пяти существующих строк. Остальные строки сохрани.

```properties
mod_id=iskra
mod_name=Iskra
mod_version=0.1.0
mod_group_id=dev.iskra
mod_license=All Rights Reserved
```

В **новой копии шаблона** убери только демонстрационные `src/main/java/com/example/examplemod` с тремя Java-файлами и `src/main/resources/assets/examplemod`. В `src/main/templates/META-INF/neoforge.mods.toml` замени текст Example mod description. на описание «Мастерская кристаллов». Сохрани подстановки вида `${mod_id}`. Файл build.gradle расширяет их при сборке.

Каждый заголовок ниже — путь **от папки с gradlew.bat**. Создай недостающие каталоги и файлы. Содержимое блока замени целиком, сохрани в UTF-8. В Windows расширения должны быть видны. В коде и путях ресурсов регистр важен.

## 2. Собери по частям

Для [урока 1.04](../01-base/04.md) можно сначала убрать из Iskra.java поля CRYSTAL_BLOCK и CRYSTAL_BLOCK_ITEM и условие с BUILDING_BLOCKS вместе с его телом. Оставь регистр BLOCKS и его подключение. Добавь модель кристалла и переводы. Когда предмет виден, верни объявления блока и условие в уроке 1.05. Для быстрого восстановления используй все файлы целиком.

#### `src/main/java/dev/iskra/Iskra.java`

```java
package dev.iskra;

import net.minecraft.world.item.BlockItem;
import net.minecraft.world.item.CreativeModeTabs;
import net.minecraft.world.item.Item;
import net.minecraft.world.level.block.Block;
import net.minecraft.world.level.block.SoundType;
import net.minecraft.world.level.block.state.BlockBehaviour;
import net.neoforged.bus.api.IEventBus;
import net.neoforged.fml.common.Mod;
import net.neoforged.neoforge.event.BuildCreativeModeTabContentsEvent;
import net.neoforged.neoforge.registries.DeferredBlock;
import net.neoforged.neoforge.registries.DeferredItem;
import net.neoforged.neoforge.registries.DeferredRegister;

@Mod(Iskra.ID)
public final class Iskra {
    public static final String ID = "iskra";
    static final DeferredRegister.Blocks BLOCKS = DeferredRegister.createBlocks(ID);
    static final DeferredRegister.Items ITEMS = DeferredRegister.createItems(ID);

    static final DeferredItem<Item> CRYSTAL = ITEMS.registerSimpleItem(
            "crystal", new Item.Properties().stacksTo(32));

    static final DeferredBlock<Block> CRYSTAL_BLOCK = BLOCKS.registerSimpleBlock(
            "crystal_block", BlockBehaviour.Properties.of()
                    .strength(1.5F).sound(SoundType.AMETHYST).lightLevel(state -> 8));
    static final DeferredItem<BlockItem> CRYSTAL_BLOCK_ITEM =
            ITEMS.registerSimpleBlockItem(CRYSTAL_BLOCK);

    public Iskra(IEventBus bus) {
        // Новые практикумы будут добавлять вызовы здесь.
        BLOCKS.register(bus);
        ITEMS.register(bus);
        bus.addListener(this::tabs);
    }

    private void tabs(BuildCreativeModeTabContentsEvent event) {
        if (event.getTabKey() == CreativeModeTabs.INGREDIENTS) {
            event.accept(CRYSTAL);
        }
        if (event.getTabKey() == CreativeModeTabs.BUILDING_BLOCKS) {
            event.accept(CRYSTAL_BLOCK_ITEM);
        }
    }
}
```

#### `src/main/resources/assets/iskra/lang/ru_ru.json`

```json
{
  "item.iskra.crystal": "Кристалл искры",
  "block.iskra.crystal_block": "Блок искры"
}
```

#### `src/main/resources/assets/iskra/lang/en_us.json`

```json
{
  "item.iskra.crystal": "Spark Crystal",
  "block.iskra.crystal_block": "Spark Block"
}
```

#### `src/main/resources/assets/iskra/models/item/crystal.json`

```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "minecraft:item/amethyst_shard"
  }
}
```

#### `src/main/resources/assets/iskra/models/item/crystal_block.json`

```json
{
  "parent": "iskra:block/crystal_block"
}
```

#### `src/main/resources/assets/iskra/models/block/crystal_block.json`

```json
{
  "parent": "minecraft:block/cube_all",
  "textures": {
    "all": "minecraft:block/amethyst_block"
  }
}
```

#### `src/main/resources/assets/iskra/blockstates/crystal_block.json`

```json
{
  "variants": {
    "": {
      "model": "iskra:block/crystal_block"
    }
  }
}
```

#### `src/main/resources/data/iskra/recipe/crystal.json`

```json
{
  "type": "minecraft:crafting_shapeless",
  "ingredients": [
    {
      "item": "minecraft:amethyst_shard"
    },
    {
      "item": "minecraft:glowstone_dust"
    }
  ],
  "result": {
    "id": "iskra:crystal",
    "count": 2
  }
}
```

#### `src/main/resources/data/iskra/recipe/crystal_block.json`

```json
{
  "type": "minecraft:crafting_shaped",
  "pattern": [
    "##",
    "##"
  ],
  "key": {
    "#": {
      "item": "iskra:crystal"
    }
  },
  "result": {
    "id": "iskra:crystal_block",
    "count": 1
  }
}
```

#### `src/main/resources/data/iskra/loot_table/blocks/crystal_block.json`

```json
{
  "type": "minecraft:block",
  "pools": [
    {
      "rolls": 1,
      "entries": [
        {
          "type": "minecraft:item",
          "name": "iskra:crystal_block"
        }
      ],
      "conditions": [
        {
          "condition": "minecraft:survives_explosion"
        }
      ]
    }
  ]
}
```

#### `src/main/resources/data/minecraft/tags/block/mineable/pickaxe.json`

```json
{
  "replace": false,
  "values": [
    "iskra:crystal_block"
  ]
}
```

## 3. Проверка без догадок

В терминале проекта последовательно выполни команды. Клиент занимает терминал до закрытия окна.

```powershell
.\gradlew.bat clean build
.\gradlew.bat runClient
```

В новом творческом мире с командами выполни в чате по одной строке.

```text
/give @s minecraft:amethyst_shard 2
/give @s minecraft:glowstone_dust 2
/give @s minecraft:iron_pickaxe
/gamemode survival
```

1. Открой инвентарь. В сетке 2 × 2 положи по одному аметисту и светопыли в любые две ячейки. Забери результат дважды, всего должно получиться четыре кристалла.
2. Распредели по одному кристаллу в каждую из четырёх ячеек. Должен появиться один блок. Поставь его в тёмном месте. Появится свет.
3. Сломай блок железной киркой в выживании. Подбери один блок. Вернись в творчество через `/gamemode creative`. Проверь названия на двух языках и отдельную команду `/give @s iskra:crystal 33` при свободном инвентаре. Должны появиться стопки 32 и 1.
4. Символы во второй модели блока ссылаются на встроенные материалы игры. Сходство с аметистом здесь ожидаемо. Для своего рисунка создай PNG 16 × 16 в `assets/iskra/textures/item/crystal.png` под resources и замени layer0 на `iskra:item/crystal`.
5. Сохрани копию исходников, скриншот сетки и `build/libs/iskra-0.1.0.jar`. Поздние практикумы добавляют новые файлы к этой версии. В любой момент можно открыть чистую копию и повторить один из них отдельно, если указаны все зависимости.

**Контрольное изменение.** Сделай рецепт из девяти кристаллов. Понадобится верстак, три строки `"###"` и новая проверка на 8 и 9. Зафиксируй результат и верни базовую цену 4. Если предмет есть по команде, но крафт отсутствует, ищи в `run/logs/latest.log` имя JSON и проверь `recipe` в единственном числе.

---

[К оглавлению модуля](../01-base/README.md) · [Проверка проекта](../guide/final.md) · [Помощь](../guide/help.md)
