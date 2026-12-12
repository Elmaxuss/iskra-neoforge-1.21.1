[Карта курса](../README.md) / [Уроки модуля](../07-machines/README.md)

# Расширение 7.07. Рецепт из JSON

Работай в копии [пресса](machine.md), сохранив рабочую фиксированную версию. В конструктор Iskra перед регистрами добавь ещё одну строку.

```java
Pressing.register(bus);
```

Ниже у типа и сериализатора одинаковое имя в разных реестрах. Первая пара кодеков читает данные файла. Вторая сохраняет порядок полей в сетевом протоколе. Вход — одна стопка. Контракт учебной машины ограничивает выход одним предметом за операцию, поэтому используется SINGLE_ITEM_CODEC.

#### `src/main/java/dev/iskra/Pressing.java`

```java
package dev.iskra;

import com.mojang.serialization.MapCodec;
import com.mojang.serialization.codecs.RecordCodecBuilder;
import java.util.function.Supplier;
import net.minecraft.core.HolderLookup;
import net.minecraft.core.registries.Registries;
import net.minecraft.network.RegistryFriendlyByteBuf;
import net.minecraft.network.codec.ByteBufCodecs;
import net.minecraft.network.codec.StreamCodec;
import net.minecraft.resources.ResourceLocation;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.item.crafting.*;
import net.minecraft.world.level.Level;
import net.neoforged.bus.api.IEventBus;
import net.neoforged.neoforge.registries.DeferredRegister;

record Pressing(Ingredient input, int cost, ItemStack result) implements Recipe<SingleRecipeInput> {
    static Supplier<RecipeType<Pressing>> TYPE;
    static Supplier<RecipeSerializer<Pressing>> SERIALIZER;

    static void register(IEventBus bus) {
        var types = DeferredRegister.create(Registries.RECIPE_TYPE, Iskra.ID);
        TYPE = types.register("pressing", () -> RecipeType.simple(
                ResourceLocation.fromNamespaceAndPath(Iskra.ID, "pressing")));
        types.register(bus);
        var serializers = DeferredRegister.create(Registries.RECIPE_SERIALIZER, Iskra.ID);
        SERIALIZER = serializers.register("pressing", Serializer::new);
        serializers.register(bus);
    }

    @Override public boolean matches(SingleRecipeInput in, Level world) {
        return input.test(in.item()) && in.item().getCount() >= cost;
    }
    @Override public ItemStack assemble(SingleRecipeInput in, HolderLookup.Provider access) {
        return result.copy();
    }
    @Override public ItemStack getResultItem(HolderLookup.Provider access) { return result.copy(); }
    @Override public boolean canCraftInDimensions(int w, int h) { return w >= 1 && h >= 1; }
    @Override public RecipeType<Pressing> getType() { return TYPE.get(); }
    @Override public RecipeSerializer<Pressing> getSerializer() { return SERIALIZER.get(); }

    static final class Serializer implements RecipeSerializer<Pressing> {
        static final MapCodec<Pressing> FILE = RecordCodecBuilder.mapCodec(instance ->
                instance.group(
                        Ingredient.CODEC_NONEMPTY.fieldOf("input").forGetter(Pressing::input),
                        com.mojang.serialization.Codec.intRange(1, 32).fieldOf("cost").forGetter(Pressing::cost),
                        ItemStack.SINGLE_ITEM_CODEC.fieldOf("result").forGetter(Pressing::result)
                ).apply(instance, Pressing::new));
        static final StreamCodec<RegistryFriendlyByteBuf, Pressing> NETWORK = StreamCodec.composite(
                Ingredient.CONTENTS_STREAM_CODEC, Pressing::input,
                ByteBufCodecs.VAR_INT, Pressing::cost,
                ItemStack.STREAM_CODEC, Pressing::result,
                Pressing::new);
        @Override public MapCodec<Pressing> codec() { return FILE; }
        @Override public StreamCodec<RegistryFriendlyByteBuf, Pressing> streamCodec() { return NETWORK; }
    }
}
```

#### `src/main/resources/data/iskra/recipe/compress.json`

```json
{
  "type": "iskra:pressing",
  "input": {
    "item": "iskra:crystal"
  },
  "cost": 4,
  "result": {
    "id": "iskra:crystal_block"
  }
}
```

## Подключи правило к машине

В Press.java замени **только тело** статического метода tick на этот блок. Уже имеющиеся параметры level, pos, state и press сохраняются.

```java
var input = new net.minecraft.world.item.crafting.SingleRecipeInput(press.items.getStackInSlot(0));
var found = level.getRecipeManager().getRecipeFor(Pressing.TYPE.get(), input, level);
if (found.isEmpty() || !press.items.getStackInSlot(1).isEmpty()) {
    if (press.progress != 0) {
        press.progress = 0;
        press.setChanged();
    }
    return;
}
var recipe = found.get().value();
if (++press.progress >= TIME) {
    var output = recipe.assemble(input, level.registryAccess());
    press.items.extractItem(0, recipe.cost(), false);
    press.items.setStackInSlot(1, output);
    press.progress = 0;
}
press.setChanged();
```

Оставь один рецепт и один вид входа, чтобы исключить неоднозначность. Для поддержки других ингредиентов пересмотри ограничение в useItemOn. Для разных рецептов сохраняй идентификатор активного правила и сбрасывай прогресс при смене. Для большого парка машин исследуй кэш последнего совпадения и его сброс при перезагрузке данных.

**Опыт.** Выдай три кристалла при исходной цене 4. Пресс ждёт. В чистой копии поставь цену 3, перезапусти и повтори цикл. Теперь после TIME появится один блок. Изменённый JSON нужно пересобрать в ресурсы, одного сохранения вкладки редактора бывает недостаточно.

---

[К оглавлению модуля](../07-machines/README.md) · [Проверка проекта](../guide/final.md) · [Помощь](../guide/help.md)
