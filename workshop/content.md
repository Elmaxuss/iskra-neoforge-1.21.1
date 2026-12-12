[Карта курса](../README.md) / [Уроки модуля](../05-content/README.md)

# Практикум 5. Праздник света

Создай короткую программу демонстрации для друга. В тестовом мире оператор пишет /spark, видит искры и наблюдает эффект 10 секунд. Та же способность получается в варочной стойке. Кристаллы можно купить у жителя. Для озвучивания используем событие со ссылкой на встроенный звук.

В [основе проекта](base.md) добавь одну строку в конструктор Iskra, перед `BLOCKS.register(bus);`. Новые файлы ниже указаны от корня проекта.

```java
Festival.register(bus);
```

#### `src/main/java/dev/iskra/Festival.java`

```java
package dev.iskra;

import net.minecraft.commands.Commands;
import net.minecraft.core.particles.ParticleTypes;
import net.minecraft.core.registries.Registries;
import net.minecraft.resources.ResourceLocation;
import net.minecraft.sounds.SoundEvent;
import net.minecraft.sounds.SoundSource;
import net.minecraft.world.effect.*;
import net.minecraft.world.entity.LivingEntity;
import net.minecraft.world.entity.npc.VillagerProfession;
import net.minecraft.world.item.*;
import net.minecraft.world.item.alchemy.*;
import net.minecraft.world.item.trading.ItemCost;
import net.minecraft.world.item.trading.MerchantOffer;
import net.neoforged.bus.api.IEventBus;
import net.neoforged.neoforge.common.NeoForge;
import net.neoforged.neoforge.event.RegisterCommandsEvent;
import net.neoforged.neoforge.event.brewing.RegisterBrewingRecipesEvent;
import net.neoforged.neoforge.event.village.VillagerTradesEvent;
import net.neoforged.neoforge.registries.DeferredRegister;

final class Festival {
    static final class Warmth extends MobEffect {
        Warmth() { super(MobEffectCategory.BENEFICIAL, 0xFFA848); }
        @Override public boolean shouldApplyEffectTickThisTick(int ticks, int amp) {
            return ticks % 40 == 0;
        }
        @Override public boolean applyEffectTick(LivingEntity entity, int amp) {
            if (!entity.level().isClientSide) entity.heal(1F + amp);
            return true;
        }
    }

    static void register(IEventBus bus) {
        var sounds = DeferredRegister.create(Registries.SOUND_EVENT, Iskra.ID);
        var bell = sounds.register("bell", () -> SoundEvent.createVariableRangeEvent(
                ResourceLocation.fromNamespaceAndPath(Iskra.ID, "bell")));
        sounds.register(bus);
        var effects = DeferredRegister.create(Registries.MOB_EFFECT, Iskra.ID);
        var warmth = effects.register("warmth", Warmth::new);
        effects.register(bus);
        var potions = DeferredRegister.create(Registries.POTION, Iskra.ID);
        var tea = potions.register("tea", () -> new Potion(new MobEffectInstance(warmth, 200)));
        potions.register(bus);

        NeoForge.EVENT_BUS.addListener((RegisterBrewingRecipesEvent event) ->
                event.getBuilder().addMix(Potions.AWKWARD, Iskra.CRYSTAL.get(), tea));
        NeoForge.EVENT_BUS.addListener((RegisterCommandsEvent event) ->
                event.getDispatcher().register(Commands.literal("spark")
                        .requires(source -> source.hasPermission(2))
                        .executes(ctx -> {
                            var p = ctx.getSource().getPlayerOrException();
                            var world = p.serverLevel();
                            p.addEffect(new MobEffectInstance(warmth, 200));
                            world.playSound(null, p.blockPosition(), bell.get(),
                                    SoundSource.PLAYERS, 0.6F, 1F);
                            world.sendParticles(ParticleTypes.END_ROD, p.getX(), p.getY() + 1,
                                    p.getZ(), 16, 0.4, 0.5, 0.4, 0.02);
                            return 1;
                        })));
        NeoForge.EVENT_BUS.addListener((VillagerTradesEvent event) -> {
            if (event.getType() == VillagerProfession.LIBRARIAN) {
                event.getTrades().get(1).add((trader, random) -> new MerchantOffer(
                        new ItemCost(Items.EMERALD, 2), new ItemStack(Iskra.CRYSTAL.get(), 3),
                        8, 2, 0.05F));
            }
        });
    }
}
```

#### `src/main/resources/assets/iskra/sounds.json`

```json
{
  "bell": {
    "subtitle": "subtitle.iskra.bell",
    "sounds": [
      {
        "name": "minecraft:block.amethyst_block.chime",
        "type": "event"
      }
    ]
  }
}
```

**Подготовка оформления.** В lang добавь ключи `effect.iskra.warmth`, `item.minecraft.potion.effect.tea` и `subtitle.iskra.bell`. Для своего значка нарисуй прозрачный PNG 18 × 18 в `src/main/resources/assets/iskra/textures/mob_effect/warmth.png`. Без него графический клиент может показать заглушку, даже если сервер лечит игрока.

**Сценарий проверки**

1. После перезапуска выполни `/playsound iskra:bell player @s`. Затем `/spark`. Нужен игрок с правами на команды. Ожидай один звук и группу искр. Значок эффекта должен исчезнуть через 200 тиков.
2. Для отдельной проверки варки подготовь неловкое зелье, топливо стойки и один кристалл. Проверь заполненную бутылку и отдельно обычную воду, которая не должна запускать этот рецепт.
3. Проверь предложения нескольких новых библиотекарей. Добавленный обмен попадает в случайную выборку. Уже созданный список у старого жителя не доказывает ошибку.
4. Замени длительность в команде на 80, оставив зелью 200. Объясни, почему эти два вызова не меняют определение Warmth.

**Развитие проекта.** Поменяй воспроизводимый звук на собственный по уроку 5.02. Сохрани значение громкости и проверь, что субтитр и звук совпадают.

---

[К оглавлению модуля](../05-content/README.md) · [Проверка проекта](../guide/final.md) · [Помощь](../guide/help.md)
