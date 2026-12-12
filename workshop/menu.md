[Карта курса](../README.md) / [Уроки модуля](../07-machines/README.md)

# Расширение 7.03. Рабочий экран пресса

[Урок 7.03](../07-machines/03.md) · [Ручная версия пресса](machine.md)

Добавь это расширение **после** проверки ручного пресса. Здесь появится окно с двумя ячейками, инвентарём и полосой. Оно заменит получение блока щелчком пустой рукой. Изготовление по-прежнему происходит в PressEntity.tick, даже когда окно закрыто. Подходит и версия с [рецептом из JSON](recipe.md).

В конструктор Iskra после вызова Press.register(bus) добавь одну строку.

```java
PressMenu.register(bus);
```

**Где происходит обмен.** Сервер вызывает open с настоящей машиной. При открытии клиент создаёт меню по конструктору из двух параметров с временными пустыми слотами. Система контейнеров передаёт значения и запросы на перенос. В клиентской части press == null, поэтому графика читает синхронизированную ячейку, а не поля объекта в мире. Для числа до 100 подходит DataSlot.

```text
PressEntity.items ──→ серверное меню ──→ клиентское меню ──→ экран
   реальный слот        номер слота         копия              значок
PressEntity.progress ──→ DataSlot ──→ progress() ──→ длина полосы
```

#### `src/main/java/dev/iskra/PressMenu.java`

```java
package dev.iskra;

import java.util.function.Supplier;
import net.minecraft.core.registries.Registries;
import net.minecraft.network.chat.Component;
import net.minecraft.world.SimpleMenuProvider;
import net.minecraft.world.entity.player.Inventory;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.flag.FeatureFlags;
import net.minecraft.world.inventory.*;
import net.minecraft.world.item.ItemStack;
import net.neoforged.bus.api.IEventBus;
import net.neoforged.neoforge.items.ItemStackHandler;
import net.neoforged.neoforge.items.SlotItemHandler;
import net.neoforged.neoforge.registries.DeferredRegister;

final class PressMenu extends AbstractContainerMenu {
    static Supplier<MenuType<PressMenu>> TYPE;
    private final Press.PressEntity machine;
    private final DataSlot clock;

    static void register(IEventBus bus) {
        var menus = DeferredRegister.create(Registries.MENU, Iskra.ID);
        TYPE = menus.register("press", () ->
                new MenuType<>(PressMenu::new, FeatureFlags.DEFAULT_FLAGS));
        menus.register(bus);
    }

    static void open(Press.PressEntity machine, Player player) {
        player.openMenu(new SimpleMenuProvider(
                (id, inventory, owner) -> new PressMenu(id, inventory, machine),
                Component.translatable("block.iskra.press")));
    }

    PressMenu(int id, Inventory player) { this(id, player, null); }

    private PressMenu(int id, Inventory player, Press.PressEntity press) {
        super(TYPE.get(), id);
        machine = press;
        var storage = press == null ? new ItemStackHandler(2) : press.items;
        addSlot(new SlotItemHandler(storage, 0, 44, 35) {
            @Override public boolean mayPlace(ItemStack in) { return in.is(Iskra.CRYSTAL.get()); }
        });
        addSlot(new SlotItemHandler(storage, 1, 116, 35) {
            @Override public boolean mayPlace(ItemStack in) { return false; }
        });
        for (int row = 0; row < 3; row++) {
            for (int col = 0; col < 9; col++) {
                addSlot(new Slot(player, 9 + row * 9 + col, 8 + col * 18, 84 + row * 18));
            }
        }
        for (int col = 0; col < 9; col++) {
            addSlot(new Slot(player, col, 8 + col * 18, 142));
        }
        clock = addDataSlot(press == null ? DataSlot.standalone() : new DataSlot() {
            @Override public int get() { return press.progress; }
            @Override public void set(int ignored) {}
        });
    }

    int progress() { return clock.get(); }

    @Override public boolean stillValid(Player player) {
        if (machine == null) return true;
        var level = machine.getLevel();
        var pos = machine.getBlockPos();
        return level != null && level == player.level() && level.getBlockEntity(pos) == machine
                && stillValid(ContainerLevelAccess.create(level, pos), player,
                        machine.getBlockState().getBlock());
    }

    @Override public ItemStack quickMoveStack(Player player, int index) {
        if (index < 0 || index >= slots.size()) return ItemStack.EMPTY;
        Slot slot = slots.get(index);
        if (!slot.hasItem() || !slot.mayPickup(player)) return ItemStack.EMPTY;
        ItemStack current = slot.getItem();
        ItemStack original = current.copy();
        boolean moved = index < 2
                ? moveItemStackTo(current, 2, slots.size(), true)
                : current.is(Iskra.CRYSTAL.get()) && moveItemStackTo(current, 0, 1, false);
        if (!moved || current.getCount() == original.getCount()) return ItemStack.EMPTY;
        if (current.isEmpty()) slot.setByPlayer(ItemStack.EMPTY);
        else slot.setChanged();
        slot.onTake(player, current);
        if (machine != null) machine.setChanged();
        return original;
    }
}
```

#### `src/main/java/dev/iskra/PressScreen.java`

```java
package dev.iskra;

import net.minecraft.client.gui.GuiGraphics;
import net.minecraft.client.gui.screens.inventory.AbstractContainerScreen;
import net.minecraft.network.chat.Component;
import net.minecraft.world.entity.player.Inventory;
import net.neoforged.api.distmarker.Dist;
import net.neoforged.bus.api.SubscribeEvent;
import net.neoforged.fml.common.EventBusSubscriber;
import net.neoforged.neoforge.client.event.RegisterMenuScreensEvent;

@EventBusSubscriber(modid = Iskra.ID, value = Dist.CLIENT)
public final class PressScreen extends AbstractContainerScreen<PressMenu> {
    @SubscribeEvent
    public static void register(RegisterMenuScreensEvent e) {
        e.register(PressMenu.TYPE.get(), PressScreen::new);
    }

    public PressScreen(PressMenu menu, Inventory inventory, Component title) {
        super(menu, inventory, title);
    }

    @Override protected void renderBg(GuiGraphics g, float partialTick, int mouseX, int mouseY) {
        int x = leftPos;
        int y = topPos;
        g.fill(x - 2, y - 2, x + imageWidth + 2, y + imageHeight + 2, 0xFF262336);
        g.fill(x, y, x + imageWidth, y + imageHeight, 0xFFE6DFCA);
        for (var slot : menu.slots) {
            int sx = x + slot.x;
            int sy = y + slot.y;
            g.fill(sx - 1, sy - 1, sx + 17, sy + 17, 0xFF746B66);
            g.fill(sx, sy, sx + 16, sy + 16, 0xFFA8A18D);
        }
        int width = 40 * menu.progress() / Press.PressEntity.TIME;
        g.fill(x + 68, y + 40, x + 108, y + 46, 0xFF383446);
        g.fill(x + 68, y + 40, x + 68 + width, y + 46, 0xFFEA903D);
    }

    @Override public void render(GuiGraphics g, int mouseX, int mouseY, float delta) {
        super.render(g, mouseX, mouseY, delta);
        renderTooltip(g, mouseX, mouseY);
    }
}
```

## Открой меню со стороны сервера

В Press.java внутри класса PressBlock замени **весь** метод useWithoutItem вместе с аннотацией на следующий. Метод useItemOn для прямого добавления кристалла остаётся.

```java
@Override protected InteractionResult useWithoutItem(BlockState state, Level level,
        BlockPos pos, Player player, BlockHitResult hit) {
    if (!player.getMainHandItem().isEmpty()) return InteractionResult.PASS;
    if (!level.isClientSide && level.getBlockEntity(pos) instanceof PressEntity press) {
        PressMenu.open(press, player);
    }
    return InteractionResult.sidedSuccess(level.isClientSide);
}
```

Добавь `"block.iskra.press": "Пресс искр"` в русский перевод. Открой ПКМ пустой рукой. Положи 8 кристаллов через Shift + щелчок. Выйди из меню примерно посередине и вернись. Должен быть один результат и четыре кристалла. Попытайся вставить лишний предмет в правый слот. Попытка отклоняется. После изъятия блока начинается второй цикл.

**Проверка индексов.** В цикле row=0, col=0 имя слота в инвентаре игрока равно 9. В списке меню это третий добавленный слот с индексом 2. Поэтому при быстром переносе диапазон инвентаря начинается с 2, а не с 9. Верхняя граница moveItemStackTo не включается.

**Для доработки.** Шкала показывает время до завершения партии. Последний тик сразу сбрасывает счётчик, поэтому полная шкала может не задерживаться на экране. Добавь подсветку занятого выхода. При изменении цены или допустимых ингредиентов пересмотри ограничения mayPlace, quickMoveStack и useItemOn одновременно.

---

[К оглавлению модуля](../07-machines/README.md) · [Проверка проекта](../guide/final.md) · [Помощь](../guide/help.md)
