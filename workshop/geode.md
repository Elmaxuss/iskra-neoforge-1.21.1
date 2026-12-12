[Карта курса](../README.md)

# Лабораторная работа 6.06. Разрез жеоды

![Разрез жеоды с наружным слоем тёмного базальта, белой полосой кальцита и фиолетовыми кристаллами внутри.](../images/geode.png)

Вернись к [уроку о слоях](../06-world/06.md) после первой проверки. Работай с [основным модом](base.md). Подключи одну настроенную особенность без естественного размещения. Вначале мы исследуем форму.

#### `src/main/resources/data/iskra/worldgen/configured_feature/sun_geode.json`

```json
{
  "type":"minecraft:geode",
  "config":{
    "blocks":{
      "filling_provider":{"type":"minecraft:simple_state_provider","state":{"Name":"minecraft:air"}},
      "inner_layer_provider":{"type":"minecraft:simple_state_provider","state":{"Name":"iskra:crystal_block"}},
      "alternate_inner_layer_provider":{"type":"minecraft:simple_state_provider","state":{"Name":"minecraft:budding_amethyst"}},
      "middle_layer_provider":{"type":"minecraft:simple_state_provider","state":{"Name":"minecraft:calcite"}},
      "outer_layer_provider":{"type":"minecraft:simple_state_provider","state":{"Name":"minecraft:smooth_basalt"}},
      "inner_placements":[{"Name":"minecraft:amethyst_cluster"}],
      "cannot_replace":"#minecraft:features_cannot_replace",
      "invalid_blocks":"#minecraft:geode_invalid_blocks"
    },
    "layers":{"filling":1.7,"inner_layer":2.2,"middle_layer":3.2,"outer_layer":4.2},
    "crack":{"generate_crack_chance":0.0},
    "use_potential_placements_chance":0.45,
    "use_alternate_layer0_chance":0.2,
    "placements_require_layer0_alternate":true,
    "invalid_blocks_threshold":1
  }
}
```

В новом мире спустись в режиме наблюдателя в сплошной камень и выполни `/place feature iskra:sun_geode ~ ~ ~`. Не запускай на участке с постройками. Измерь наружный диаметр по координатам в F3 и найди самый яркий материал. Увеличь generate_crack_chance до 1.0, перезапусти клиент и выбери **новую** точку. Повтори три раза. Эта вероятность разрешает попытку сделать трещину, а внешний вид зависит и от окружения.

Для самостоятельной работы подключи эту особенность через отдельные placed_feature и biome_modifier по образцу [жилы](world.md). Вместо count используй `{"type":"minecraft:rarity_filter","chance":24}`. Это в среднем одна прошедшая проверка на 24 чанка до последующих ограничений. На пробной копии поставь 1, чтобы быстрее проверить высоту. Верни редкость после отладки.
