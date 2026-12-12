[Карта курса](../README.md) / [Уроки модуля](../05-content/README.md)

# Расширение 5.14. Жидкая искра

[Урок 5.14](../05-content/14.md) · [Мод-основа](base.md) · [Хранение в баке](../07-machines/12.md)

Сначала определи, какая запись нужна каждому участнику. Ведро ссылается на источник. Источник и поток получают конфигурацию, в которой есть ссылки на ведро и блок. Вынеси эти ссылки в поставщики. Вызов get() безопасен, когда запись уже готова к чтению, а не в момент создания самого списка.

В конструктор Iskra перед регистрами добавь строку.

```java
Resin.register(bus);
```

В образце полный и текучий варианты используют ссылочные текстуры воды и оранжевый оттенок. Модель ведра временно ссылается на обычное ведро воды, поэтому добавь в перевод `item.iskra.resin_bucket` строку «Жидкая искра» и до собственных текстур ориентируйся на имя.

#### `src/main/java/dev/iskra/Resin.java`

```java
package dev.iskra;

import java.util.function.Supplier;
import net.minecraft.core.registries.Registries;
import net.minecraft.world.item.*;
import net.minecraft.world.level.block.Blocks;
import net.minecraft.world.level.block.LiquidBlock;
import net.minecraft.world.level.block.state.BlockBehaviour;
import net.neoforged.bus.api.IEventBus;
import net.neoforged.neoforge.fluids.BaseFlowingFluid;
import net.neoforged.neoforge.fluids.FluidType;
import net.neoforged.neoforge.registries.DeferredRegister;
import net.neoforged.neoforge.registries.NeoForgeRegistries;

final class Resin {
    static Supplier<FluidType> TYPE;
    static Supplier<BaseFlowingFluid.Source> STILL;
    static Supplier<BaseFlowingFluid.Flowing> FLOW;
    static Supplier<LiquidBlock> BLOCK;
    static Supplier<BucketItem> BUCKET;

    static BaseFlowingFluid.Properties props() {
        return new BaseFlowingFluid.Properties(TYPE, STILL, FLOW)
                .block(BLOCK).bucket(BUCKET).tickRate(12).levelDecreasePerBlock(2);
    }

    static void register(IEventBus bus) {
        var types = DeferredRegister.create(NeoForgeRegistries.Keys.FLUID_TYPES, Iskra.ID);
        TYPE = types.register("resin", () -> new FluidType(FluidType.Properties.create()
                .descriptionId("fluid_type.iskra.resin").density(1200)
                .viscosity(1800).canConvertToSource(false)));
        types.register(bus);

        var fluids = DeferredRegister.create(Registries.FLUID, Iskra.ID);
        STILL = fluids.register("resin", () -> new BaseFlowingFluid.Source(props()));
        FLOW = fluids.register("flowing_resin", () -> new BaseFlowingFluid.Flowing(props()));
        fluids.register(bus);

        BLOCK = Iskra.BLOCKS.register("resin", () -> new LiquidBlock(STILL.get(),
                BlockBehaviour.Properties.ofFullCopy(Blocks.WATER)));
        BUCKET = Iskra.ITEMS.register("resin_bucket", () -> new BucketItem(STILL.get(),
                new Item.Properties().stacksTo(1).craftRemainder(Items.BUCKET)));
    }
}
```

#### `src/main/java/dev/iskra/ResinClient.java`

```java
package dev.iskra;

import net.minecraft.client.renderer.ItemBlockRenderTypes;
import net.minecraft.client.renderer.RenderType;
import net.minecraft.resources.ResourceLocation;
import net.neoforged.api.distmarker.Dist;
import net.neoforged.bus.api.SubscribeEvent;
import net.neoforged.fml.common.EventBusSubscriber;
import net.neoforged.fml.event.lifecycle.FMLClientSetupEvent;
import net.neoforged.neoforge.client.extensions.common.IClientFluidTypeExtensions;
import net.neoforged.neoforge.client.extensions.common.RegisterClientExtensionsEvent;

@EventBusSubscriber(modid = Iskra.ID, value = Dist.CLIENT)
public final class ResinClient {
    @SubscribeEvent
    public static void textures(RegisterClientExtensionsEvent event) {
        event.registerFluidType(new IClientFluidTypeExtensions() {
            @Override public ResourceLocation getStillTexture() {
                return ResourceLocation.withDefaultNamespace("block/water_still");
            }
            @Override public ResourceLocation getFlowingTexture() {
                return ResourceLocation.withDefaultNamespace("block/water_flow");
            }
            @Override public int getTintColor() { return 0xFFECAE3B; }
        }, Resin.TYPE.get());
    }

    @SubscribeEvent
    public static void setup(FMLClientSetupEvent event) {
        event.enqueueWork(() -> {
            ItemBlockRenderTypes.setRenderLayer(Resin.STILL.get(), RenderType.translucent());
            ItemBlockRenderTypes.setRenderLayer(Resin.FLOW.get(), RenderType.translucent());
        });
    }
}
```

#### `src/main/resources/assets/iskra/models/item/resin_bucket.json`

```json
{
  "parent": "minecraft:item/water_bucket"
}
```

#### `src/main/resources/assets/iskra/blockstates/resin.json`

```json
{
  "variants": {
    "": {
      "model": "minecraft:block/water"
    }
  }
}
```

## Протокол проверки

1. Создай в одноразовом мире неглубокий каменный бассейн с твёрдым дном. Поставь источник через `/setblock ~2 ~ ~ iskra:resin`. Подожди несколько игровых секунд. Через F3 сравни центральный и крайний блоки.
2. Выдай `/give @s iskra:resin_bucket`. Перейди в выживание. Поставь источник и забери его пустым ведром. Проверь имя полученного предмета.
3. Подставь tickRate(30) и повтори на новой площадке. Меняй отдельно скорость обновления и levelDecreasePerBlock, чтобы различать время и дальность течения.
4. Для проверки бака из 7.12 измени условие на `s -> s.getFluid() == Resin.STILL.get()` и подавай стопку именно этой жидкости. Сравни до и после в mB.

**Что ещё отделено от регистрации.** Отдельные звуки наполнения и опустошения, вид под поверхностью, собственные спрайты и взаимодействия с другими жидкостями остаются внешним оформлением и правилами твоего проекта. Не добавляй жидкость в тег воды автоматически, иначе сработают другие механики, проверяющие этот тег.

---

[К оглавлению модуля](../05-content/README.md) · [Проверка проекта](../guide/final.md) · [Помощь](../guide/help.md)
