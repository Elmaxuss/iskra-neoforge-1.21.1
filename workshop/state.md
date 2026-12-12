[Карта курса](../README.md) / [Уроки модуля](../03-state/README.md)

# Практикум 3. Две лампы и два накопителя

Собери один блок с флагом lit и один предмет с целочисленным компонентом. Лампа хранит состояние в позиции мира. Значение заряда включается в данные ItemStack. Ограничиваем накопитель одним предметом в стопке. В этом примере используем системную строку для отладки числа.

В [основе проекта](base.md) добавь одну строку в конструктор Iskra, перед `BLOCKS.register(bus);`. Новые файлы ниже указаны от корня проекта.

```java
StateLab.register(bus);
```

#### `src/main/java/dev/iskra/StateLab.java`

```java
package dev.iskra;

import com.mojang.serialization.Codec;
import com.mojang.serialization.MapCodec;
import net.minecraft.core.BlockPos;
import net.minecraft.core.registries.Registries;
import net.minecraft.network.chat.Component;
import net.minecraft.network.codec.ByteBufCodecs;
import net.minecraft.world.*;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.item.Item;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.level.Level;
import net.minecraft.world.level.block.Block;
import net.minecraft.world.level.block.state.*;
import net.minecraft.world.level.block.state.properties.BlockStateProperties;
import net.minecraft.world.level.block.state.properties.BooleanProperty;
import net.minecraft.world.phys.BlockHitResult;
import net.neoforged.bus.api.IEventBus;
import net.neoforged.neoforge.registries.DeferredRegister;

final class StateLab {
    static void register(IEventBus bus) {
        var components = DeferredRegister.createDataComponents(Registries.DATA_COMPONENT_TYPE, Iskra.ID);
        var charge = components.<Integer>registerComponentType("charge",
                b -> b.persistent(Codec.intRange(0, 10)).networkSynchronized(ByteBufCodecs.VAR_INT));
        components.register(bus);
        Iskra.ITEMS.register("cell", () -> new Item(new Item.Properties().stacksTo(1)) {
            @Override
            public InteractionResultHolder<ItemStack> use(Level level, Player player, InteractionHand hand) {
                ItemStack stack = player.getItemInHand(hand);
                if (!level.isClientSide) {
                    int next = (stack.getOrDefault(charge.get(), 0) + 1) % 11;
                    stack.set(charge.get(), next);
                    player.displayClientMessage(Component.literal("Charge " + next), true);
                }
                return InteractionResultHolder.sidedSuccess(stack, level.isClientSide);
            }
        });

        var lamp = Iskra.BLOCKS.register("lamp", () -> new Lamp(BlockBehaviour.Properties.of()
                .strength(1.0F).lightLevel(state -> state.getValue(Lamp.LIT) ? 13 : 0)));
        Iskra.ITEMS.registerSimpleBlockItem(lamp);
    }

    static final class Lamp extends Block {
        static final BooleanProperty LIT = BlockStateProperties.LIT;
        static final MapCodec<Lamp> CODEC = simpleCodec(Lamp::new);

        Lamp(Properties props) {
            super(props);
            registerDefaultState(defaultBlockState().setValue(LIT, false));
        }

        @Override
        protected MapCodec<Lamp> codec() { return CODEC; }

        @Override
        protected void createBlockStateDefinition(StateDefinition.Builder<Block, BlockState> builder) {
            builder.add(LIT);
        }

        @Override
        protected InteractionResult useWithoutItem(BlockState state, Level level, BlockPos pos,
                Player player, BlockHitResult hit) {
            if (!level.isClientSide) level.setBlock(pos, state.cycle(LIT), Block.UPDATE_ALL);
            return InteractionResult.sidedSuccess(level.isClientSide);
        }
    }
}
```

#### `src/main/resources/assets/iskra/models/item/cell.json`

```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "minecraft:item/echo_shard"
  }
}
```

#### `src/main/resources/assets/iskra/models/item/lamp.json`

```json
{
  "parent": "minecraft:block/redstone_lamp"
}
```

#### `src/main/resources/assets/iskra/blockstates/lamp.json`

```json
{
  "variants": {
    "lit=false": {
      "model": "minecraft:block/redstone_lamp"
    },
    "lit=true": {
      "model": "minecraft:block/redstone_lamp_on"
    }
  }
}
```

#### `src/main/resources/data/iskra/loot_table/blocks/lamp.json`

```json
{
  "type": "minecraft:block",
  "pools": [
    {
      "rolls": 1,
      "entries": [
        {
          "type": "minecraft:item",
          "name": "iskra:lamp"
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

Выполни команды `/give @s iskra:lamp 2` и `/give @s iskra:cell 2`. Для переключения используй пустую руку. Для зарядки нажимай ПКМ в воздухе. Дважды заряди левый накопитель, один раз правый, выйди и снова загрузи мир. Следующие нажатия должны показать 3 и 2. Проверь переход 10 → 0. Серверный код гарантирует этот диапазон, а Codec защищает формат сохранения.

**Разбор для расширения.** Замени зацикливание на `Math.min(10, old + 1)` с явным чтением old. Сравни логику с проверкой вместимости счёта в J.25. Поставь лампы рядом и переключи только одну. Рассеянный свет может осветить и соседку, поэтому проверяй именно значение lit через F3.

---

[К оглавлению модуля](../03-state/README.md) · [Проверка проекта](../guide/final.md) · [Помощь](../guide/help.md)
