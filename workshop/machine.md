[Карта курса](../README.md) / [Уроки модуля](../07-machines/README.md)

# Практикум 7. Пресс, который не теряет предметы

Задача — принять кристаллы по одному. Когда их четыре и выход пуст, за 100 тиков сделать один блок. Выход намеренно вмещает одну готовую партию. ПКМ пустой основной рукой получает результат. Если он ещё не готов, игрок видит счётчики. При разрушении остатки выпадают отдельно. Для первого опыта обходимся без графического меню.

**Как читать большой файл.** Найди register и назови три зарегистрированных объекта. Затем открой тело PressEntity, проследи один вызов tick. После этого вернись к useItemOn. В конце разбери saveAdditional и loadAdditional. Поле TYPE получает ссылку при загрузке, а конкретное содержимое принадлежит каждой позиции отдельно.

В [основе проекта](base.md) добавь одну строку в конструктор Iskra, перед `BLOCKS.register(bus);`. Новые файлы ниже указаны от корня проекта.

```java
Press.register(bus);
```

#### `src/main/java/dev/iskra/Press.java`

```java
package dev.iskra;

import com.mojang.serialization.MapCodec;
import java.util.function.Supplier;
import net.minecraft.core.BlockPos;
import net.minecraft.core.HolderLookup;
import net.minecraft.core.registries.Registries;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.network.chat.Component;
import net.minecraft.world.*;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.level.Level;
import net.minecraft.world.level.block.*;
import net.minecraft.world.level.block.entity.*;
import net.minecraft.world.level.block.state.BlockBehaviour;
import net.minecraft.world.level.block.state.BlockState;
import net.minecraft.world.phys.BlockHitResult;
import net.neoforged.bus.api.IEventBus;
import net.neoforged.neoforge.items.ItemStackHandler;
import net.neoforged.neoforge.registries.DeferredRegister;

final class Press {
    static Supplier<BlockEntityType<PressEntity>> TYPE;

    static void register(IEventBus bus) {
        var block = Iskra.BLOCKS.register("press",
                () -> new PressBlock(BlockBehaviour.Properties.of().strength(2F)));
        Iskra.ITEMS.registerSimpleBlockItem(block);
        var types = DeferredRegister.create(Registries.BLOCK_ENTITY_TYPE, Iskra.ID);
        TYPE = types.register("press", () ->
                BlockEntityType.Builder.of(PressEntity::new, block.get()).build(null));
        types.register(bus);
    }

    static final class PressEntity extends BlockEntity {
        static final int TIME = 100;
        int progress;
        final ItemStackHandler items = new ItemStackHandler(2) {
            @Override protected void onContentsChanged(int slot) { setChanged(); }
        };

        PressEntity(BlockPos pos, BlockState state) {
            super(TYPE.get(), pos, state);
        }

        static void tick(Level level, BlockPos pos, BlockState state, PressEntity press) {
            var input = press.items.getStackInSlot(0);
            boolean ready = input.is(Iskra.CRYSTAL.get()) && input.getCount() >= 4
                    && press.items.getStackInSlot(1).isEmpty();
            if (!ready) {
                if (press.progress != 0) {
                    press.progress = 0;
                    press.setChanged();
                }
                return;
            }
            press.progress++;
            if (press.progress >= TIME) {
                press.items.extractItem(0, 4, false);
                press.items.setStackInSlot(1, new ItemStack(Iskra.CRYSTAL_BLOCK_ITEM.get()));
                press.progress = 0;
            }
            press.setChanged();
        }

        @Override
        protected void saveAdditional(CompoundTag tag, HolderLookup.Provider lookup) {
            super.saveAdditional(tag, lookup);
            tag.put("Inventory", items.serializeNBT(lookup));
            tag.putInt("Progress", progress);
        }

        @Override
        protected void loadAdditional(CompoundTag tag, HolderLookup.Provider lookup) {
            super.loadAdditional(tag, lookup);
            if (tag.contains("Inventory")) items.deserializeNBT(lookup, tag.getCompound("Inventory"));
            progress = Math.clamp(tag.getInt("Progress"), 0, TIME - 1);
        }
    }

    static final class PressBlock extends BaseEntityBlock {
        static final MapCodec<PressBlock> CODEC = simpleCodec(PressBlock::new);
        PressBlock(Properties properties) { super(properties); }

        @Override protected MapCodec<PressBlock> codec() { return CODEC; }
        @Override protected RenderShape getRenderShape(BlockState state) { return RenderShape.MODEL; }
        @Override public BlockEntity newBlockEntity(BlockPos pos, BlockState state) {
            return new PressEntity(pos, state);
        }

        @Override public <T extends BlockEntity> BlockEntityTicker<T> getTicker(
                Level level, BlockState state, BlockEntityType<T> type) {
            return level.isClientSide ? null : createTickerHelper(type, TYPE.get(), PressEntity::tick);
        }

        @Override protected ItemInteractionResult useItemOn(ItemStack stack, BlockState state,
                Level level, BlockPos pos, Player player, InteractionHand hand, BlockHitResult hit) {
            if (!stack.is(Iskra.CRYSTAL.get())) return ItemInteractionResult.PASS_TO_DEFAULT_BLOCK_INTERACTION;
            if (!level.isClientSide && level.getBlockEntity(pos) instanceof PressEntity press) {
                ItemStack rest = press.items.insertItem(0, stack.copyWithCount(1), false);
                if (rest.isEmpty()) stack.consume(1, player);
            }
            return ItemInteractionResult.sidedSuccess(level.isClientSide);
        }

        @Override protected InteractionResult useWithoutItem(BlockState state, Level level,
                BlockPos pos, Player player, BlockHitResult hit) {
            if (!level.isClientSide && level.getBlockEntity(pos) instanceof PressEntity press) {
                ItemStack result = press.items.extractItem(1, 1, false);
                if (!result.isEmpty()) {
                    player.getInventory().placeItemBackInInventory(result);
                } else {
                    int n = press.items.getStackInSlot(0).getCount();
                    player.displayClientMessage(Component.literal(
                            "Input " + n + " | " + press.progress + "/" + PressEntity.TIME), true);
                }
            }
            return InteractionResult.sidedSuccess(level.isClientSide);
        }

        @Override protected void onRemove(BlockState state, Level level, BlockPos pos,
                BlockState next, boolean moving) {
            if (!state.is(next.getBlock()) && !level.isClientSide
                    && level.getBlockEntity(pos) instanceof PressEntity press) {
                for (int i = 0; i < press.items.getSlots(); i++) {
                    popResource(level, pos, press.items.extractItem(i, 64, false));
                }
            }
            super.onRemove(state, level, pos, next, moving);
        }
    }
}
```

#### `src/main/resources/assets/iskra/models/item/press.json`

```json
{
  "parent": "minecraft:block/copper_block"
}
```

#### `src/main/resources/assets/iskra/blockstates/press.json`

```json
{
  "variants": {
    "": {
      "model": "minecraft:block/copper_block"
    }
  }
}
```

#### `src/main/resources/data/iskra/loot_table/blocks/press.json`

```json
{
  "type": "minecraft:block",
  "pools": [
    {
      "rolls": 1,
      "entries": [
        {
          "type": "minecraft:item",
          "name": "iskra:press"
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

## Приёмка в выживании

Выдай себе два пресса, кирку и 11 кристаллов. Поставь блоки рядом с промежутком. Переключись в выживание. Для проверки пустой рукой освободи обе руки. Не используй творческий режим при подсчёте расхода.

| Шаг | Что должно произойти |
|---|---|
| Внеси три кристалла в левый пресс и подожди | Input 3, прогресс 0. В правом Input 0 |
| Добавь ещё пять в левый | После пяти секунд в слоте 1 лежит один блок, на входе остаются четыре |
| Не забирай блок ещё 10 секунд | Вторая порция не расходуется. Проверь через `/data get block X Y Z` с координатами своего пресса |
| Забери первый блок, дождись и забери второй | У тебя два блока. На входе 0 |
| Внеси три оставшихся кристалла в правый, перезайди в мир и сломай его | Возвращаются три кристалла и сам пресс |

Проверка сохранности — 2 × 4 + 3 = 11. Чтобы проверить промежуточный прогресс, временно поставь TIME = 1200, начни новую партию, выйди через меню после десяти секунд и проверь счётчик при повторном входе.

**Граница примера.** Это ручной пресс с фиксированной ценой, без интерфейса автоматизации. Если откроешь слоты для труб, защити слот выхода от вставки и проверь тип каждого входа. Метод useWithoutItem может вызываться также после передачи обычного взаимодействия с неподходящим предметом. Для строгого правила «только пустая рука» добавь в начале проверку `if (!player.getMainHandItem().isEmpty()) return InteractionResult.PASS;`.

---

[К оглавлению модуля](../07-machines/README.md) · [Проверка проекта](../guide/final.md) · [Помощь](../guide/help.md)
