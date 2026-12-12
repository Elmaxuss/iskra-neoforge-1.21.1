[Карта курса](../README.md) / [Уроки модуля](../02-gear/README.md)

# Практикум 2. Материал, кирка и комплект горняка

Сначала повтори логику J.32. Один слушатель проверит условия для конкретного игрока. Состав комплекта определяем по точным предметам. Для рисунка используем ссылки на встроенные железные детали. Для своей версии замени пути в моделях и ArmorMaterial.Layer. Здесь бонусом служит короткое ускорение добычи.

В [основе проекта](base.md) добавь одну строку в конструктор Iskra, перед `BLOCKS.register(bus);`. Новые файлы ниже указаны от корня проекта.

```java
Gear.register(bus);
```

#### `src/main/java/dev/iskra/Gear.java`

```java
package dev.iskra;

import java.util.List;
import java.util.Map;
import net.minecraft.core.registries.Registries;
import net.minecraft.resources.ResourceLocation;
import net.minecraft.sounds.SoundEvents;
import net.minecraft.tags.BlockTags;
import net.minecraft.world.effect.MobEffectInstance;
import net.minecraft.world.effect.MobEffects;
import net.minecraft.world.entity.EquipmentSlot;
import net.minecraft.world.item.*;
import net.minecraft.world.item.crafting.Ingredient;
import net.neoforged.bus.api.IEventBus;
import net.neoforged.neoforge.common.NeoForge;
import net.neoforged.neoforge.common.SimpleTier;
import net.neoforged.neoforge.event.tick.PlayerTickEvent;
import net.neoforged.neoforge.registries.DeferredRegister;

final class Gear {
    static void register(IEventBus bus) {
        Tier tier = new SimpleTier(BlockTags.INCORRECT_FOR_IRON_TOOL,
                360, 7F, 2F, 15, () -> Ingredient.of(Iskra.CRYSTAL.get()));
        Iskra.ITEMS.register("pick", () -> new PickaxeItem(tier, new Item.Properties()
                .attributes(DiggerItem.createAttributes(tier, 1F, -2.8F))));

        var materials = DeferredRegister.create(Registries.ARMOR_MATERIAL, Iskra.ID);
        var spark = materials.register("spark", () -> new ArmorMaterial(
                Map.of(ArmorItem.Type.HELMET, 2, ArmorItem.Type.CHESTPLATE, 6,
                       ArmorItem.Type.LEGGINGS, 5, ArmorItem.Type.BOOTS, 2),
                14, SoundEvents.ARMOR_EQUIP_IRON, () -> Ingredient.of(Iskra.CRYSTAL.get()),
                List.of(new ArmorMaterial.Layer(ResourceLocation.withDefaultNamespace("iron"))),
                0F, 0F));
        materials.register(bus);
        var hat = Iskra.ITEMS.register("hat", () -> new ArmorItem(spark, ArmorItem.Type.HELMET,
                new Item.Properties().durability(180)));
        var coat = Iskra.ITEMS.register("coat", () -> new ArmorItem(spark, ArmorItem.Type.CHESTPLATE,
                new Item.Properties().durability(260)));
        var pants = Iskra.ITEMS.register("pants", () -> new ArmorItem(spark, ArmorItem.Type.LEGGINGS,
                new Item.Properties().durability(240)));
        var boots = Iskra.ITEMS.register("boots", () -> new ArmorItem(spark, ArmorItem.Type.BOOTS,
                new Item.Properties().durability(200)));

        NeoForge.EVENT_BUS.addListener((PlayerTickEvent.Post event) -> {
            var p = event.getEntity();
            if (p.level().isClientSide || p.tickCount % 20 != 0) return;
            if (p.getItemBySlot(EquipmentSlot.HEAD).is(hat.get())
                    && p.getItemBySlot(EquipmentSlot.CHEST).is(coat.get())
                    && p.getItemBySlot(EquipmentSlot.LEGS).is(pants.get())
                    && p.getItemBySlot(EquipmentSlot.FEET).is(boots.get())) {
                p.addEffect(new MobEffectInstance(MobEffects.DIG_SPEED, 45, 0, true, false));
            }
        });
    }
}
```

#### `src/main/resources/assets/iskra/models/item/pick.json`

```json
{
  "parent": "minecraft:item/iron_pickaxe"
}
```

#### `src/main/resources/assets/iskra/models/item/hat.json`

```json
{
  "parent": "minecraft:item/iron_helmet"
}
```

#### `src/main/resources/assets/iskra/models/item/coat.json`

```json
{
  "parent": "minecraft:item/iron_chestplate"
}
```

#### `src/main/resources/assets/iskra/models/item/pants.json`

```json
{
  "parent": "minecraft:item/iron_leggings"
}
```

#### `src/main/resources/assets/iskra/models/item/boots.json`

```json
{
  "parent": "minecraft:item/iron_boots"
}
```

#### `src/main/resources/data/minecraft/tags/item/trimmable_armor.json`

```json
{
  "replace": false,
  "values": [
    "iskra:hat",
    "iskra:coat",
    "iskra:pants",
    "iskra:boots"
  ]
}
```

#### `src/main/resources/data/minecraft/tags/item/pickaxes.json`

```json
{
  "replace": false,
  "values": [
    "iskra:pick"
  ]
}
```

Впиши названия в ru_ru и en_us по ключу item.iskra.имя. Проверь build и runClient. Предметы в этом и следующих практикумах выдавай через `/give @s iskra:pick`, меняя последний сегмент. Добавление во вкладки и переводы остаются повторением 1.04.

| Опыт | Ожидание |
|---|---|
| Надеты три части | Ускорение не возникает |
| Надеты четыре | Не позже чем через 20 тиков появится эффект I |
| Сняты ботинки | Без других источников бонус иссякнет за 45 тиков |
| Повреждённая кирка и кристалл на наковальне | Кристалл принимается как ремонтный материал |
| Ботинки в кузнечном столе с узором и материалом | Отделка доступна |

**Разбор.** Выдача эффекта происходит на игровой шине отдельно от реестров. Проверка по tickCount пропускает 19 вызовов из 20. Не снимай ускорение принудительно при снятии шлема, иначе сотрёшь бонус зелья. Ссылки на железные модели — временное оформление. Придумай свою палитру и проверь внешний вид надетого комплекта.

---

[К оглавлению модуля](../02-gear/README.md) · [Проверка проекта](../guide/final.md) · [Помощь](../guide/help.md)
