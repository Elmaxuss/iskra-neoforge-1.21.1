[Карта курса](../README.md) / [Уроки модуля](../08-entities/README.md)

# Практикум 8. Наземный светляк

Тип сущности, её решение куда идти и сохранение работают в общей части. Геометрия и выбор текстуры нужны только клиенту. Создадим два прямоугольных сегмента, укладывающихся в текстурный лист 16 × 16. Для первого опыта используем цвета встроенных блоков. Это наземный жук с покачиванием корпуса. Полёт потребовал бы отдельной навигации и контроллера.

В [основе проекта](base.md) добавь одну строку в конструктор Iskra, перед `BLOCKS.register(bus);`. Новые файлы ниже указаны от корня проекта.

```java
Beetle.register(bus);
```

#### `src/main/java/dev/iskra/Beetle.java`

```java
package dev.iskra;

import java.util.function.Supplier;
import net.minecraft.core.registries.Registries;
import net.minecraft.nbt.CompoundTag;
import net.minecraft.network.syncher.*;
import net.minecraft.world.entity.*;
import net.minecraft.world.entity.ai.attributes.Attributes;
import net.minecraft.world.entity.ai.goal.*;
import net.minecraft.world.level.Level;
import net.minecraft.world.level.levelgen.Heightmap;
import net.minecraft.core.Direction;
import net.neoforged.neoforge.event.entity.RegisterSpawnPlacementsEvent;
import net.neoforged.bus.api.IEventBus;
import net.neoforged.neoforge.event.entity.EntityAttributeCreationEvent;
import net.neoforged.neoforge.registries.DeferredRegister;

public final class Beetle extends PathfinderMob {
    static Supplier<EntityType<Beetle>> TYPE;
    private static final EntityDataAccessor<Boolean> GOLD =
            SynchedEntityData.defineId(Beetle.class, EntityDataSerializers.BOOLEAN);

    static void register(IEventBus bus) {
        var types = DeferredRegister.create(Registries.ENTITY_TYPE, Iskra.ID);
        TYPE = types.register("beetle", () -> EntityType.Builder
                .of(Beetle::new, MobCategory.CREATURE)
                .sized(0.45F, 0.35F).build("iskra:beetle"));
        types.register(bus);
        bus.addListener((RegisterSpawnPlacementsEvent event) ->
                event.register(TYPE.get(), SpawnPlacementTypes.ON_GROUND,
                        Heightmap.Types.MOTION_BLOCKING_NO_LEAVES,
                        (type, world, reason, pos, random) -> world.getRawBrightness(pos, 0) > 8
                                && world.getBlockState(pos.below())
                                        .isFaceSturdy(world, pos.below(), Direction.UP),
                        RegisterSpawnPlacementsEvent.Operation.REPLACE));
        bus.addListener((EntityAttributeCreationEvent e) -> e.put(TYPE.get(),
                Mob.createMobAttributes().add(Attributes.MAX_HEALTH, 8)
                        .add(Attributes.MOVEMENT_SPEED, 0.22).build()));
    }

    private Beetle(EntityType<? extends Beetle> type, Level level) { super(type, level); }

    @Override protected void registerGoals() {
        goalSelector.addGoal(0, new FloatGoal(this));
        goalSelector.addGoal(1, new WaterAvoidingRandomStrollGoal(this, 1.0));
        goalSelector.addGoal(2, new RandomLookAroundGoal(this));
    }

    @Override protected void defineSynchedData(SynchedEntityData.Builder builder) {
        super.defineSynchedData(builder);
        builder.define(GOLD, false);
    }

    boolean gold() { return entityData.get(GOLD); }

    @Override public void addAdditionalSaveData(CompoundTag tag) {
        super.addAdditionalSaveData(tag);
        tag.putBoolean("Gold", gold());
    }

    @Override public void readAdditionalSaveData(CompoundTag tag) {
        super.readAdditionalSaveData(tag);
        entityData.set(GOLD, tag.getBoolean("Gold"));
    }
}
```

#### `src/main/java/dev/iskra/BeetleView.java`

```java
package dev.iskra;

import net.minecraft.client.model.HierarchicalModel;
import net.minecraft.client.model.geom.*;
import net.minecraft.client.model.geom.builders.*;
import net.minecraft.client.renderer.entity.*;
import net.minecraft.resources.ResourceLocation;
import net.neoforged.api.distmarker.Dist;
import net.neoforged.bus.api.SubscribeEvent;
import net.neoforged.fml.common.EventBusSubscriber;
import net.neoforged.neoforge.client.event.EntityRenderersEvent;

@EventBusSubscriber(modid = Iskra.ID, value = Dist.CLIENT)
public final class BeetleView {
    private static final ModelLayerLocation LAYER = new ModelLayerLocation(
            ResourceLocation.fromNamespaceAndPath(Iskra.ID, "beetle"), "main");

    @SubscribeEvent
    public static void layers(EntityRenderersEvent.RegisterLayerDefinitions event) {
        event.registerLayerDefinition(LAYER, () -> {
            MeshDefinition mesh = new MeshDefinition();
            var body = mesh.getRoot().addOrReplaceChild("body",
                    CubeListBuilder.create().texOffs(0, 0).addBox(-2, -3, -2, 4, 3, 4),
                    PartPose.offset(0, 23, 0));
            body.addOrReplaceChild("head",
                    CubeListBuilder.create().texOffs(0, 8).addBox(-1.5F, -2, -2, 3, 2, 2),
                    PartPose.offset(0, 0, -2));
            return LayerDefinition.create(mesh, 16, 16);
        });
    }

    @SubscribeEvent
    public static void renderers(EntityRenderersEvent.RegisterRenderers event) {
        event.registerEntityRenderer(Beetle.TYPE.get(), View::new);
    }

    static final class Shape extends HierarchicalModel<Beetle> {
        final ModelPart root;
        Shape(ModelPart root) { this.root = root; }
        @Override public ModelPart root() { return root; }
        @Override public void setupAnim(Beetle beetle, float stride, float speed,
                float age, float yaw, float pitch) {
            var body = root.getChild("body");
            body.y = 23 + (float) Math.sin(age * 0.35) * 0.5F;
            body.getChild("head").yRot = (float) Math.toRadians(yaw);
        }
    }

    static final class View extends MobRenderer<Beetle, Shape> {
        View(EntityRendererProvider.Context context) {
            super(context, new Shape(context.bakeLayer(LAYER)), 0.2F);
        }
        @Override public ResourceLocation getTextureLocation(Beetle mob) {
            String name = mob.gold() ? "gold_block" : "emerald_block";
            return ResourceLocation.withDefaultNamespace("textures/block/" + name + ".png");
        }
    }
}
```

Класс уже объявляет ограничения места появления. Для естественного спавна дополнительно подключи [модификатор биома из 8.04](../08-entities/04.md). До этого момента проверяем только создание командой.

Запусти клиент и выполни в чате первой командой создание обычного, второй — золотого жука.

```text
/summon iskra:beetle ~2 ~ ~ {PersistenceRequired:1b}
/summon iskra:beetle ~-2 ~ ~ {Gold:1b,PersistenceRequired:1b}
```

Проверь, что у разных жуков разные цвета, после перезапуска они сохранились, тело покачивается и голова смотрит по сторонам. Ключ перевода `entity.iskra.beetle`. Геометрия использует настоящие части модели. Для собственного оформления нарисуй два PNG 16 × 16 и верни из getTextureLocation пути вида `ResourceLocation.fromNamespaceAndPath(Iskra.ID, "textures/entity/beetle.png")`.

**Развитие.** Вариант выбирается явно при создании для надёжной проверки. Для случайного назначения используй серверный finalizeSpawn. При чтении сохранения сохрани старый вариант. Для ручной проверки подойди к одному жуку и введи `/data get entity @e[type=iskra:beetle,sort=nearest,limit=1] Gold`.

---

[К оглавлению модуля](../08-entities/README.md) · [Проверка проекта](../guide/final.md) · [Помощь](../guide/help.md)
