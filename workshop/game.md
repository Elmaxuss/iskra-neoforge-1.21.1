[Карта курса](../README.md)

# Зачёт по Java. Шахта, которую можно пройти

![Вагонетка с фиолетовыми кристаллами на рельсах под деревянными балками шахты.](../images/mine.png)

[Уроки Java](../java/README.md) · [Вернуться к J.35](../java/35.md)

**Задача.** Игрок в одиночку должен сделать два блока и выйти. На экране есть строка состояния. Каждая команда меняет не более одного шага игры. При неправильном вводе игрок видит подсказку и сохраняет ресурсы. Один и тот же код обработки работает с ручным вводом и с заранее заданной последовательностью команд.

## Договоримся о правилах

| Команда | Условие | Изменение |
|---|---|---|
| mine | Есть энергия | Минус 1 энергия, плюс 2 руды |
| rest | Энергия ниже 2 | Плюс 1 энергия |
| craft | Есть 4 руды | Минус 4 руды, плюс 1 блок |
| status | Всегда | Только показ |
| exit | Всегда | Завершение |
| Любая другая | Всегда | Подсказка, без изменений |

Начальное состояние в порядке «руда, энергия, блоки» равно (0, 2, 0). Если делать только mine, конечной цели достичь нельзя. Почему? Запиши кратчайший маршрут на бумаге. Пройдись по нему карандашом, обновляя каждую колонку.

## Что напишешь сам

1. Создай отдельную папку `game` и файл Main.java. Начни с Hero из J.35. Вынеси лимит и стоимость в константы. Добавь приватное поле блоков.
2. Опиши состояние через record State. Метод snapshot возвращает новый снимок. Вспомни J.31. Проверь через вывод до первого действия.
3. Метод step принимает строку и возвращает короткое имя результата. Добавь отказ при нехватке ресурса. Убери печать из этого метода, чтобы его было удобно тестировать.
4. Создай цикл ввода с `hasNextLine()`. После каждой команды покажи снимок. Отдельно проверь пустую строку, заглавные буквы, несколько пробелов. Команда exit должна выйти из цикла.
5. Вместо ручного ввода выполни набор проверок при запуске с параметром test. Если результат отличается, программа должна сообщить команду и оба состояния.

**Подсказка 1.** В строке `java Main.java test` слово test попадает в args[0]. Доступ к первому элементу делай только после проверки длины массива.

**Подсказка 2.** Одна новая игра и второй игрок — два объекта Hero. Вспомни J.19. Сравнивай снимки через equals. Возвращай значения в каждой ветви выражения switch. В блоке такой ветви `yield` передаёт результат самому switch.

## Сценарии приёмки

| Действия со старта | Ожидается | Что проверяют |
|---|---|---|
| rest, rest | (0, 2, 0) | Верхняя граница |
| craft | (0, 2, 0) | Запрет отрицательного запаса |
| mine, mine, mine | (4, 0, 0) | Ограничение энергии |
| mine, mine, craft, craft | (0, 0, 1) | Однократность расхода |
| mine, mine, craft, rest, rest, mine, mine, craft | (0, 0, 2) | Полный маршрут |

<details>
<summary>Эталон для сравнения после своей попытки</summary>

### Main.java

```java
import java.util.Locale;
import java.util.Scanner;

public class Main {
    record State(int ore, int energy, int blocks) {}

    static class Hero {
        private static final int CAP = 2;
        private static final int COST = 4;
        private int energy = CAP;
        private int ore;
        private int blocks;

        State snapshot() { return new State(ore, energy, blocks); }

        String step(String command) {
            return switch (command.strip().toLowerCase(Locale.ROOT)) {
                case "mine" -> {
                    if (energy == 0) yield "Rest first";
                    energy--;
                    ore += 2;
                    yield "Found 2";
                }
                case "rest" -> {
                    if (energy == CAP) yield "Already rested";
                    energy++;
                    yield "Energy +1";
                }
                case "craft" -> {
                    if (ore < COST) yield "Need more ore";
                    ore -= COST;
                    blocks++;
                    yield "Made a block";
                }
                case "status" -> "Inventory";
                default -> "Try mine, rest, craft, status or exit";
            };
        }
    }

    static void expect(Hero hero, String action, State expected) {
        hero.step(action);
        State actual = hero.snapshot();
        if (!expected.equals(actual)) {
            throw new AssertionError(action + " expected " + expected + " got " + actual);
        }
    }

    static void test() {
        Hero a = new Hero();
        Hero b = new Hero();
        expect(a, "rest", new State(0, 2, 0));
        expect(a, "craft", new State(0, 2, 0));
        expect(a, "  MiNe ", new State(2, 1, 0));
        expect(a, "mine", new State(4, 0, 0));
        expect(a, "mine", new State(4, 0, 0));
        expect(a, "", new State(4, 0, 0));
        expect(a, "craft", new State(0, 0, 1));
        expect(a, "craft", new State(0, 0, 1));
        expect(b, "status", new State(0, 2, 0));
        expect(a, "rest", new State(0, 1, 1));
        expect(a, "rest", new State(0, 2, 1));
        expect(a, "mine", new State(2, 1, 1));
        expect(a, "mine", new State(4, 0, 1));
        expect(a, "craft", new State(0, 0, 2));
        System.out.println("14 checks OK");
    }

    public static void main(String[] args) {
        if (args.length > 0 && args[0].equals("test")) {
            test();
            return;
        }
        Hero hero = new Hero();
        Scanner in = new Scanner(System.in);
        System.out.println("Make 2 blocks. Commands: mine, rest, craft, status, exit");
        System.out.println(hero.snapshot());
        while (in.hasNextLine()) {
            String cmd = in.nextLine().strip();
            if (cmd.equalsIgnoreCase("exit")) break;
            System.out.println(hero.step(cmd));
            System.out.println(hero.snapshot());
            if (hero.snapshot().blocks() >= 2) {
                System.out.println("Workshop ready!");
                break;
            }
        }
    }
}
```

Запусти `java Main.java test`. Ожидай `14 checks OK`. В обычном режиме запускай `java Main.java`. Четыре похода дают восемь руды, для них нужны ещё два отдыха. Прибавь два крафта, и получится восемь полезных команд. Более короткий путь при этих правилах невозможен. После второго блока игра завершается сама.

</details>

## Один следующий шаг

Поставь COST = 5, **не меняя проверки**. Найди первую ошибку, рассчитай новые ожидаемые состояния и обнови тест. Затем добавь журнал последних пяти команд через ArrayList. Объясни, какие методы можно было бы перенести на сервер Minecraft и почему Scanner в моде перестанет быть нужен.

Готов переходить к [первому моду](../01-base/README.md), если понимаешь полный путь одной команды, видишь ошибку на границе и можешь добавить действие, не меняя три других.
