[Карта курса](../README.md)

# Пять автоматических GameTest для проекта

[Механизм GameTest в документации NeoForge 1.21.1](https://docs.neoforged.net/docs/1.21.1/misc/gametest/) · [Сводка проверки](../guide/verification.md)

Это дополнительный практикум для конца курса. Сначала пройди [ручную проверку](../guide/final.md). Затем выполни опыты здесь в **отдельной копии разработки**, чтобы тестовые классы и сцена не попали в выпускной JAR. Сохрани оригиналы мода и мира отдельно.

## 1. Собери исходное состояние

Потребуются все [основные практикумы](README.md), включая Resin, Pressing с заменой тела tick, Beetle, Mana и JSON для жилы и жеоды. Параметры должны быть исходными — четыре кристалла на партию, 100 тиков, максимум маны 10, яркость лампы 13, здоровье жука 8. Добавь ещё три файла под `src/main/resources/data/iskra`.

| Путь под iskra | Откуда взять |
|---|---|
| worldgen/configured_feature/sun_tree.json | [6.03](../06-world/03.md) |
| worldgen/biome/glade.json | [6.10](../06-world/10.md) |
| enchantment/insight.json | [5.18](../05-content/18.md) |

Тест проверяет исходный урожай из [практикума 4](plants.md) до бонусных семян. Он не требует обычного мира, клиентских текстур, дополнительного плагина или панелей IDE. Применяется задача runGameTestServer из зафиксированного MDK. Не заменяй её runServer, это другой режим.

## 2. Создай пустую сцену 3 × 3 × 3

В отдельной папке для Java-упражнений сохрани этот **отдельный** файл `Scene.java`. Он пишет небольшой сжатый шаблон NBT в текущую папку. Все числа относятся к пустому объёму из трёх блоков по каждой оси. Отдельная сцена позволяет игровому тесту начать с известного состояния.

```java
import java.io.DataOutputStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;
import java.util.zip.GZIPOutputStream;

public class Scene {
    static void field(DataOutputStream out, int type, String name) throws Exception {
        out.writeByte(type);
        out.writeUTF(name);
    }

    public static void main(String[] args) throws Exception {
        try (var file = Files.newOutputStream(Path.of("empty.nbt"), StandardOpenOption.CREATE_NEW);
             var out = new DataOutputStream(new GZIPOutputStream(file))) {
            field(out, 10, "");
            field(out, 3, "DataVersion");
            out.writeInt(3955);
            field(out, 9, "size");
            out.writeByte(3);
            out.writeInt(3);
            for (int i = 0; i < 3; i++) out.writeInt(3);
            field(out, 9, "palette");
            out.writeByte(10);
            out.writeInt(1);
            field(out, 8, "Name");
            out.writeUTF("minecraft:air");
            out.writeByte(0);
            for (String name : new String[]{"blocks", "entities"}) {
                field(out, 9, name);
                out.writeByte(10);
                out.writeInt(0);
            }
            out.writeByte(0);
        }
    }
}
```

Выполни `java Scene.java`. При повторном запуске в той же папке получишь FileAlreadyExistsException, поскольку уже созданный файл защищён от перезаписи. Скопируй empty.nbt в `src/main/resources/data/iskra/structure/empty.nbt` тестовой копии мода.

## 3. Добавь проверки в копию проекта

### src/main/java/dev/iskra/IskraChecks.java

```java
package dev.iskra;

import net.minecraft.core.*;
import net.minecraft.core.registries.*;
import net.minecraft.resources.*;
import net.minecraft.gametest.framework.*;
import net.minecraft.world.item.*;
import net.minecraft.world.level.*;
import net.minecraft.world.level.block.*;
import net.minecraft.world.phys.*;
import net.minecraft.nbt.CompoundTag;
import net.neoforged.neoforge.gametest.*;

@GameTestHolder("iskra")
@PrefixGameTestTemplate(false)
public class IskraChecks {
    static Block block(String id) {
        return BuiltInRegistries.BLOCK.get(ResourceLocation.fromNamespaceAndPath("iskra", id));
    }

    @GameTest(template = "empty")
    public static void lamp(GameTestHelper h) {
        BlockPos at = new BlockPos(1, 1, 1);
        h.setBlock(at, block("lamp"));
        var level = h.getLevel();
        var pos = h.absolutePos(at);
        var hit = new BlockHitResult(Vec3.atCenterOf(pos), Direction.UP, pos, false);
        var player = h.makeMockPlayer(GameType.SURVIVAL);
        var off = h.getBlockState(at);
        off.useWithoutItem(level, player, hit);
        var on = h.getBlockState(at);
        h.assertTrue(on.getLightEmission(level, pos) == 13, "no light");
        on.useWithoutItem(level, player, hit);
        h.assertTrue(off.equals(h.getBlockState(at)), "not off");
        h.assertTrue(Block.getDrops(off, level, pos, null).size() == 1, "missing drop");
        h.succeed();
    }

    @GameTest(template = "empty")
    public static void press(GameTestHelper h) {
        BlockPos at = new BlockPos(1, 1, 1);
        h.setBlock(at, block("press"));
        var level = h.getLevel();
        var pos = h.absolutePos(at);
        var state = level.getBlockState(pos);
        var press = (Press.PressEntity)level.getBlockEntity(pos);
        press.items.insertItem(0, new ItemStack(Iskra.CRYSTAL.get(), 8), false);
        for (int i = 0; i < 80; i++) Press.PressEntity.tick(level, pos, state, press);
        var copy = new Press.PressEntity(pos, state);
        CompoundTag tag = new CompoundTag();
        press.saveAdditional(tag, level.registryAccess());
        copy.loadAdditional(tag, level.registryAccess());
        h.assertTrue(copy.progress == 80 && copy.items.getStackInSlot(0).getCount() == 8, "save");
        for (int i = 0; i < 121; i++) Press.PressEntity.tick(level, pos, state, copy);
        h.assertTrue(copy.items.getStackInSlot(0).getCount() == 4, "busy");
        h.assertTrue(copy.items.extractItem(1, 1, false).is(Iskra.CRYSTAL_BLOCK_ITEM.get()), "result");
        for (int i = 0; i < 100; i++) Press.PressEntity.tick(level, pos, state, copy);
        h.assertTrue(copy.items.getStackInSlot(0).isEmpty() && copy.items.getStackInSlot(1).getCount() == 1, "final");
        h.succeed();
    }

    @GameTest(template = "empty")
    public static void beetle(GameTestHelper h) {
        var b = Beetle.TYPE.get().create(h.getLevel());
        h.assertTrue(b != null  &&  b.getMaxHealth() == 8F, "beetle");
        CompoundTag tag = new CompoundTag();
        b.addAdditionalSaveData(tag);
        tag.putBoolean("Gold", true);
        b.readAdditionalSaveData(tag);
        h.assertTrue(b.gold(), "gold");
        var p = h.makeMockPlayer(GameType.SURVIVAL);
        h.assertTrue(p.getData(Mana.VALUE.get()) == 10, "mana");
        p.setData(Mana.VALUE.get(), 7);
        h.assertTrue(p.getData(Mana.VALUE.get()) == 7, "changed mana");
        h.succeed();
    }

    @GameTest(template = "empty")
    public static void extras(GameTestHelper h) {
        var access = h.getLevel().registryAccess();
        h.assertTrue(access.registryOrThrow(Registries.BIOME)
                .containsKey(ResourceLocation.fromNamespaceAndPath("iskra", "glade")), "glade");
        h.assertTrue(access.registryOrThrow(Registries.ENCHANTMENT)
                .containsKey(ResourceLocation.fromNamespaceAndPath("iskra", "insight")), "insight");
        h.assertTrue(access.registryOrThrow(Registries.CONFIGURED_FEATURE)
                .containsKey(ResourceLocation.fromNamespaceAndPath("iskra", "sun_tree")), "tree");
        h.assertTrue(Resin.STILL.get().getBucket() == Resin.BUCKET.get(), "bucket");
        h.assertTrue(Resin.FLOW.get().getSource() == Resin.STILL.get(), "source");
        h.succeed();
    }

    @GameTest(template = "empty")
    public static void resources(GameTestHelper h) {
        var level = h.getLevel();
        for(String name : new String[]{"crystal", "crystal_block"}) {
            h.assertTrue(level.getRecipeManager().byKey(ResourceLocation.fromNamespaceAndPath("iskra", name)).isPresent(), "missing recipe "+name);
        }
        var registry = level.registryAccess().registryOrThrow(Registries.CONFIGURED_FEATURE);
        h.assertTrue(registry.containsKey(ResourceLocation.fromNamespaceAndPath("iskra", "spark_vein")), "feature");
        h.assertTrue(registry.containsKey(ResourceLocation.fromNamespaceAndPath("iskra", "sun_geode")), "geode");
        h.assertTrue(level.getRecipeManager().byKey(ResourceLocation.fromNamespaceAndPath("iskra", "compress")).isPresent(), "press recipe");
        var crop = block("bloom").defaultBlockState();
        h.assertTrue(Block.getDrops(crop, level, h.absolutePos(new BlockPos(1, 1, 1)), null).size() == 1, "unripe");
        h.assertTrue(Block.getDrops(crop.setValue(CropBlock.AGE, 7), level, h.absolutePos(new BlockPos(1, 1, 1)), null).size() == 2, "ripe");
        h.succeed();
    }
}
```

## 4. Запусти и прочитай результат

В корне тестовой копии выполни по очереди.

```powershell
.\gradlew.bat runData
.\gradlew.bat runGameTestServer --console=plain
```

Строка `All 5 required tests passed` значит, что все пять сценариев завершены. Отсутствие найденных тестов — повод проверить значение @GameTestHolder и пакет класса. Ошибка о шаблоне указывает на путь structure/empty.nbt. Ошибки доступа к PressEntity или полям Iskra возникают, если тест попал в другой пакет.

| Имя | Что проверяет |
|---|---|
| lamp | Установка в тестовом мире, два щелчка, свет, выпадение |
| press | Снимок NBT на 80-м шаге, восстановление в новый экземпляр, две партии и блокировка выхода |
| resources | Загрузка рецептов, жилы и жеоды, урожай при двух возрастах |
| beetle | Фабрика и здоровье жука, вариант Gold, индивидуальное значение маны |
| extras | Биом, зачарование, дерево, соответствие источника, потока и ведра |

В тесте press логика ускорена прямыми вызовами tick. Это проверяет переходы счётчика, а настоящее прохождение времени, взаимодействие с игроком и выпадение остатков надо отдельно проверить в игре. Если меняешь правила, сначала предскажи, **какая проверка перестанет проходить**. Для учебного опыта поменяй цену на 3 и найди сообщение busy. Объясни новое значение входа. Затем верни исходную цену либо осознанно обнови все проверки под новое правило.
