[Карта курса](../README.md) / [Уроки модуля](../06-world/README.md)

# Практикум 6. Светящаяся жила в Верхнем мире

В этом опыте нет нового Java-кода. Сначала ставим заметный блок iskra:crystal_block из модуля 1. Когда проверка закончена, можно заменить его на собственную руду из 1.06. Все шаги проводи в отдельном новом мире. В серии A и B используй одинаковое зерно мира, например 4312, и разные сохранения.

Файлы добавляются к [основе проекта](base.md).

#### `src/main/resources/data/iskra/worldgen/configured_feature/spark_vein.json`

```json
{
  "type": "minecraft:ore",
  "config": {
    "size": 7,
    "discard_chance_on_air_exposure": 0,
    "targets": [
      {
        "target": {
          "predicate_type": "minecraft:tag_match",
          "tag": "minecraft:stone_ore_replaceables"
        },
        "state": {
          "Name": "iskra:crystal_block"
        }
      },
      {
        "target": {
          "predicate_type": "minecraft:tag_match",
          "tag": "minecraft:deepslate_ore_replaceables"
        },
        "state": {
          "Name": "iskra:crystal_block"
        }
      }
    ]
  }
}
```

#### `src/main/resources/data/iskra/worldgen/placed_feature/spark_vein.json`

```json
{
  "feature": "iskra:spark_vein",
  "placement": [
    {
      "type": "minecraft:count",
      "count": 12
    },
    {
      "type": "minecraft:in_square"
    },
    {
      "type": "minecraft:height_range",
      "height": {
        "type": "minecraft:uniform",
        "min_inclusive": {
          "absolute": -32
        },
        "max_inclusive": {
          "absolute": 48
        }
      }
    },
    {
      "type": "minecraft:biome"
    }
  ]
}
```

#### `src/main/resources/data/iskra/neoforge/biome_modifier/add_spark.json`

```json
{
  "type": "neoforge:add_features",
  "biomes": "#minecraft:is_overworld",
  "features": "iskra:spark_vein",
  "step": "underground_ores"
}
```

## Проверяем по слоям

1. Сначала добавь только configured_feature. Перезапусти клиент и создай тестовый мир. В творчестве подготовь изолированный массив камня в свободном месте. Выполни команды последовательно, оставаясь на одном месте. Первая заполняет только воздух и предназначена для пустой площадки. Выбери высоту, на которой область помещается внутри мира.

```text
/fill ~4 ~ ~4 ~18 ~14 ~18 minecraft:stone keep
/place feature iskra:spark_vein ~11 ~7 ~11
```

2. В режиме наблюдателя `/gamemode spectator` загляни в массив. Видны ли светящиеся блоки? Размещение зависит от подходящих целей и случайной формы. Если попытка не удалась, повтори на соседнем участке камня.
3. Подключи placed_feature и biome_modifier, снова перезапусти клиент и создай новый обычный мир. Проверь подземные области между Y = −32 и 48. Для сравнения удобно заранее выбрать несколько одинаковых координат X/Z, режим наблюдателя и число проверяемых чанков. Встроенный экран F3 показывает Chunk.
4. Во второй версии поменяй только count на 1. Сравни одинаковую выборку новых чанков при том же зерне. Ожидается тенденция к меньшему числу жил. В каждой точке совпадение не гарантируется. Если нет разницы, увеличь выборку.

**Вопрос для защиты.** Почему два файла называются spark_vein? Первый живёт в реестре настроенных особенностей, второй в реестре размещённых. Поле feature внутри второго ссылается на первый, а поле features модификатора — на второй. Имя пространства одинаково, реестры разные.

**Зависимость сохранения.** Не открывай важный мир версией без требуемых записей. Сохрани отдельные копии модов и тестовых миров для каждой серии.

---

[К оглавлению модуля](../06-world/README.md) · [Проверка проекта](../guide/final.md) · [Помощь](../guide/help.md)
