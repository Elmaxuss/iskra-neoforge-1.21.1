[Карта курса](../README.md) / [Уроки модуля](../09-mana/README.md)

# Практикум 9. Мана по клавише G

Цена вспышки 3, максимум 10. Пополнение на единицу раз в 40 игровых тиков по счётчику игрока. Задержка между успешными вспышками 10 тиков. После смерти запас сохраняется. Клавиша и рисование отделены от общей части. Две записи Java описывают обмен по сети. В запросе нет полей, а в ответе передаётся только остаток.

В [основе проекта](base.md) добавь одну строку в конструктор Iskra, перед `BLOCKS.register(bus);`. Новые файлы ниже указаны от корня проекта.

```java
Mana.register(bus);
```

#### `src/main/java/dev/iskra/Mana.java`

```java
package dev.iskra;

import java.util.function.Supplier;
import com.mojang.serialization.Codec;
import net.minecraft.core.particles.ParticleTypes;
import net.minecraft.network.RegistryFriendlyByteBuf;
import net.minecraft.network.codec.ByteBufCodecs;
import net.minecraft.network.codec.StreamCodec;
import net.minecraft.network.protocol.common.custom.CustomPacketPayload;
import net.minecraft.resources.ResourceLocation;
import net.minecraft.server.level.ServerPlayer;
import net.neoforged.bus.api.IEventBus;
import net.neoforged.neoforge.attachment.AttachmentType;
import net.neoforged.neoforge.common.NeoForge;
import net.neoforged.neoforge.event.entity.player.PlayerEvent;
import net.neoforged.neoforge.event.tick.PlayerTickEvent;
import net.neoforged.neoforge.network.PacketDistributor;
import net.neoforged.neoforge.network.event.RegisterPayloadHandlersEvent;
import net.neoforged.neoforge.registries.DeferredRegister;
import net.neoforged.neoforge.registries.NeoForgeRegistries;

final class Mana {
    static final int MAX = 10;
    static final int COST = 3;
    static Supplier<AttachmentType<Integer>> VALUE;
    static Supplier<AttachmentType<Long>> NEXT;

    static ResourceLocation id(String path) {
        return ResourceLocation.fromNamespaceAndPath(Iskra.ID, path);
    }

    record Cast() implements CustomPacketPayload {
        static final Type<Cast> TYPE = new Type<>(id("cast"));
        static final StreamCodec<RegistryFriendlyByteBuf, Cast> CODEC = StreamCodec.unit(new Cast());
        @Override public Type<Cast> type() { return TYPE; }
    }

    record Balance(int amount) implements CustomPacketPayload {
        static final Type<Balance> TYPE = new Type<>(id("balance"));
        static final StreamCodec<RegistryFriendlyByteBuf, Balance> CODEC =
                StreamCodec.composite(ByteBufCodecs.VAR_INT, Balance::amount, Balance::new);
        @Override public Type<Balance> type() { return TYPE; }
    }

    static void register(IEventBus bus) {
        var data = DeferredRegister.create(NeoForgeRegistries.Keys.ATTACHMENT_TYPES, Iskra.ID);
        VALUE = data.register("mana", () -> AttachmentType.builder(() -> MAX)
                .serialize(Codec.intRange(0, MAX)).copyOnDeath().build());
        NEXT = data.register("next_cast", () -> AttachmentType.builder(() -> 0L).build());
        data.register(bus);

        bus.addListener((RegisterPayloadHandlersEvent event) -> {
            var net = event.registrar("1");
            net.playToServer(Cast.TYPE, Cast.CODEC, (msg, ctx) -> {
                if (ctx.player() instanceof ServerPlayer p) cast(p);
            });
            net.playToClient(Balance.TYPE, Balance.CODEC, (msg, ctx) ->
                    ctx.player().setData(VALUE.get(), Math.clamp(msg.amount(), 0, MAX)));
        });
        NeoForge.EVENT_BUS.addListener((PlayerEvent.PlayerLoggedInEvent e) -> {
            if (e.getEntity() instanceof ServerPlayer p) sync(p);
        });
        NeoForge.EVENT_BUS.addListener((PlayerEvent.PlayerRespawnEvent e) -> {
            if (e.getEntity() instanceof ServerPlayer p) sync(p);
        });
        NeoForge.EVENT_BUS.addListener((PlayerEvent.PlayerChangedDimensionEvent e) -> {
            if (e.getEntity() instanceof ServerPlayer p) sync(p);
        });
        NeoForge.EVENT_BUS.addListener((PlayerTickEvent.Post e) -> {
            if (!(e.getEntity() instanceof ServerPlayer p) || p.tickCount % 40 != 0) return;
            int current = p.getData(VALUE.get());
            if (current < MAX && p.isAlive()) {
                p.setData(VALUE.get(), current + 1);
                sync(p);
            }
        });
    }

    static void cast(ServerPlayer p) {
        long now = p.serverLevel().getGameTime();
        if (!p.isAlive() || p.isSpectator() || now < p.getData(NEXT.get())) return;
        int current = p.getData(VALUE.get());
        if (current < COST) return;
        p.setData(VALUE.get(), current - COST);
        p.setData(NEXT.get(), now + 10);
        sync(p);
        p.serverLevel().sendParticles(ParticleTypes.END_ROD, p.getX(), p.getY() + 1,
                p.getZ(), 24, 0.6, 0.75, 0.6, 0.03);
    }

    static void sync(ServerPlayer player) {
        PacketDistributor.sendToPlayer(player, new Balance(player.getData(VALUE.get())));
    }
}
```

#### `src/main/java/dev/iskra/ManaClient.java`

```java
package dev.iskra;

import com.mojang.blaze3d.platform.InputConstants;
import net.minecraft.client.KeyMapping;
import net.minecraft.client.Minecraft;
import net.neoforged.api.distmarker.Dist;
import net.neoforged.bus.api.SubscribeEvent;
import net.neoforged.fml.common.EventBusSubscriber;
import net.neoforged.neoforge.client.event.ClientTickEvent;
import net.neoforged.neoforge.client.event.RegisterGuiLayersEvent;
import net.neoforged.neoforge.client.event.RegisterKeyMappingsEvent;
import net.neoforged.neoforge.client.settings.KeyConflictContext;
import net.neoforged.neoforge.network.PacketDistributor;
import org.lwjgl.glfw.GLFW;

@EventBusSubscriber(modid = Iskra.ID, value = Dist.CLIENT)
public final class ManaClient {
    static final KeyMapping KEY = new KeyMapping("key.iskra.cast", KeyConflictContext.IN_GAME,
            InputConstants.Type.KEYSYM, GLFW.GLFW_KEY_G, "key.categories.iskra");

    @SubscribeEvent public static void keys(RegisterKeyMappingsEvent event) {
        event.register(KEY);
    }

    @SubscribeEvent public static void hud(RegisterGuiLayersEvent event) {
        event.registerAboveAll(Mana.id("mana_bar"), (graphics, delta) -> {
            var mc = Minecraft.getInstance();
            if (mc.player == null || mc.options.hideGui || mc.player.isSpectator()) return;
            int value = Math.clamp(mc.player.getData(Mana.VALUE.get()), 0, Mana.MAX);
            int x = 10;
            int y = graphics.guiHeight() - 34;
            graphics.fill(x - 1, y - 1, x + 81, y + 7, 0xDD151128);
            graphics.fill(x, y, x + 80 * value / Mana.MAX, y + 6, 0xFF73DADB);
            graphics.drawString(mc.font, value + " / " + Mana.MAX, x, y - 11, 0xFFFFFFFF);
        });
    }

    @EventBusSubscriber(modid = Iskra.ID, value = Dist.CLIENT)
    public static final class Input {
        @SubscribeEvent public static void afterTick(ClientTickEvent.Post event) {
            var mc = Minecraft.getInstance();
            while (KEY.consumeClick()) {
                if (mc.player != null && mc.screen == null && !mc.player.isSpectator()) {
                    PacketDistributor.sendToServer(new Mana.Cast());
                }
            }
        }
    }
}
```

Добавь к существующему объекту переводов ru_ru пары `"key.iskra.cast": "Вспышка"` и `"key.categories.iskra": "Искра"`. В en_us добавь Cast и Iskra. Проверь сборку и запусти клиент. В настройках управления найди «Вспышка». При конфликте выбери свободную клавишу.

## План эксперимента

1. Полная шкала содержит 10. Нажми G вне меню. Ожидай искры и 7, иногда почти сразу 8 из-за фазы пополнения.
2. Установи для эксперимента `p.tickCount % 400` вместо % 40, перезапусти клиент. Два нажатия с интервалом меньше 10 тиков оплачиваются один раз. С интервалом больше 10, но меньше 400 тиков, три успешных действия дают 10 → 7 → 4 → 1 при отсутствии пополнения. Следующее действие отклоняется.
3. Проверь F1, переключение в наблюдателя и вкладку управления. Протестируй выход при неполной шкале и новый вход. Заверши опыт возвратом интервала 40.
4. При отдельном серверном тесте с двумя игроками у второго не расходуется мана первого. Эффект виден поблизости, числовой ответ получает только владелец. Для полноценной сетевой проверки на обеих сторонах нужна одна версия мода.

**Чтение кода.** В этом выпуске NeoForge обработчики регистратора по умолчанию исполняются на главном потоке соответствующей стороны. При явном переключении на сетевой поток переноси работу с миром через ctx.enqueueWork. Тип NEXT не сериализован. Задержка в этом учебном варианте сбрасывается при новом входе и создании игрока. Если требуется иная политика, сериализуй момент окончания и задай перенос отдельно. Поведение HUD не определяет, разрешено ли действие.

---

[К оглавлению модуля](../09-mana/README.md) · [Проверка проекта](../guide/final.md) · [Помощь](../guide/help.md)
