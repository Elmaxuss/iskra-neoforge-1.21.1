[Карта курса](../README.md) / [Уроки модуля](../01-base/README.md)

# Формы. Восемь блоков из одного генератора

Это самостоятельная ветка от [практикума 1](base.md). Если уже объявлял плиты и остальные формы в Iskra.java, работай с чистой копией контрольной точки, чтобы не повторить ID. В конструктор Iskra до подключения регистров добавь вызов.

```java
Shapes.register(bus);
```

Свойства копируются от близких блоков. Такой выбор сохраняет логику каменной кнопки и деревянной двери. Реестр привязывает имена, поставщик моделей описывает внешний вид. Импорты со звёздочкой здесь сокращают пример. Не смешивай классы из разных библиотек.

#### `src/main/java/dev/iskra/Shapes.java`

```java
package dev.iskra;

import net.minecraft.world.level.block.*;
import net.minecraft.world.level.block.state.BlockBehaviour.Properties;
import net.minecraft.world.level.block.state.properties.BlockSetType;
import net.neoforged.bus.api.IEventBus;
import net.neoforged.neoforge.client.model.generators.BlockStateProvider;
import net.neoforged.neoforge.data.event.GatherDataEvent;

import static dev.iskra.Iskra.*;

final class Shapes {
    static void register(IEventBus bus) {
        var slab = BLOCKS.register("slab", () ->
                new SlabBlock(Properties.ofFullCopy(Blocks.STONE_SLAB)));
        var stairs = BLOCKS.register("stairs", () -> new StairBlock(
                CRYSTAL_BLOCK.get().defaultBlockState(), Properties.ofFullCopy(Blocks.STONE_STAIRS)));
        var button = BLOCKS.register("button", () -> new ButtonBlock(
                BlockSetType.STONE, 20, Properties.ofFullCopy(Blocks.STONE_BUTTON)));
        var plate = BLOCKS.register("plate", () -> new PressurePlateBlock(
                BlockSetType.STONE, Properties.ofFullCopy(Blocks.STONE_PRESSURE_PLATE)));
        var fence = BLOCKS.register("fence", () ->
                new FenceBlock(Properties.ofFullCopy(Blocks.OAK_FENCE)));
        var wall = BLOCKS.register("wall", () ->
                new WallBlock(Properties.ofFullCopy(Blocks.COBBLESTONE_WALL)));
        var door = BLOCKS.register("door", () -> new DoorBlock(
                BlockSetType.OAK, Properties.ofFullCopy(Blocks.OAK_DOOR)));
        var hatch = BLOCKS.register("hatch", () -> new TrapDoorBlock(
                BlockSetType.OAK, Properties.ofFullCopy(Blocks.OAK_TRAPDOOR)));

        ITEMS.registerSimpleBlockItem(slab);
        ITEMS.registerSimpleBlockItem(stairs);
        ITEMS.registerSimpleBlockItem(button);
        ITEMS.registerSimpleBlockItem(plate);
        ITEMS.registerSimpleBlockItem(fence);
        ITEMS.registerSimpleBlockItem(wall);
        ITEMS.registerSimpleBlockItem(door);
        ITEMS.registerSimpleBlockItem(hatch);

        bus.addListener((GatherDataEvent event) -> {
            var out = event.getGenerator().getPackOutput();
            event.getGenerator().addProvider(event.includeClient(),
                    new BlockStateProvider(out, ID, event.getExistingFileHelper()) {
                @Override
                protected void registerStatesAndModels() {
                    var tex = mcLoc("block/amethyst_block");
                    slabBlock(slab.get(), mcLoc("block/amethyst_block"), tex);
                    stairsBlock(stairs.get(), tex);
                    buttonBlock(button.get(), tex);
                    pressurePlateBlock(plate.get(), tex);
                    fenceBlock(fence.get(), tex);
                    wallBlock(wall.get(), tex);
                    doorBlockWithRenderType(door.get(), mcLoc("block/oak_door_bottom"),
                            mcLoc("block/oak_door_top"), "cutout");
                    trapdoorBlockWithRenderType(hatch.get(), mcLoc("block/oak_trapdoor"),
                            true, "cutout");
                    itemModels().withExistingParent("slab", modLoc("block/slab"));
                    itemModels().withExistingParent("stairs", modLoc("block/stairs"));
                    itemModels().buttonInventory("button", tex);
                    itemModels().withExistingParent("plate", modLoc("block/plate"));
                    itemModels().fenceInventory("fence", tex);
                    itemModels().wallInventory("wall", tex);
                    itemModels().withExistingParent("door", mcLoc("item/generated"))
                            .texture("layer0", mcLoc("item/oak_door"));
                    itemModels().withExistingParent("hatch", modLoc("block/hatch_bottom"));
                }
            });
        });
    }
}
```

Выполни `.\gradlew.bat runData`, затем `.\gradlew.bat build` и `.\gradlew.bat runClient`. Проверь `/give @s iskra:stairs` и `/give @s iskra:door`. В сгенерированных ресурсах найди соответствие имени модели и блока. Для смены текстуры правь tex, а затем повторяй runData.

В проверенном шаблоне без других поставщиков первый запуск записал 41 JSON для восьми форм. В терминале PowerShell проверь число командой `(Get-ChildItem .\src\generated\resources\assets\iskra -Recurse -Filter *.json).Count`. При повторном запуске игры не требуется заново создавать неизменённые файлы. Если папка отсутствует или пуста, проверь вызов Shapes.register(bus) и имя мода в параметрах задачи runData.

**Самостоятельное завершение.** Генератор выпускает модели и состояния. Для игры в выживании добавь переводы, теги соединения из 1.17 и таблицы добычи. В упражнении дверь и люк используют ссылки на встроенные материалы игры. Переименовывая поле из фрагмента урока, помни, что здесь локальные переменные имеют имена door, hatch и т. д.

---

[К оглавлению модуля](../01-base/README.md) · [Проверка проекта](../guide/final.md) · [Помощь](../guide/help.md)
