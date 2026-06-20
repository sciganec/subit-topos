# Таблиця 64 архетипів

Повна відповідність між 64 гексаграмами та SUBIT-кодами
(WHO × WHERE × WHEN), використана у кейс-стаді
[`iliad-odyssey-topos.md`](iliad-odyssey-topos.md).

Таблиця звірена з ядром специфікації SUBIT-64 (канонічні бітові коди
гексаграм) і вивірена побітово: значення WHO/WHERE/WHEN отримані
прямим декодуванням b1–b6 за офіційною кодовою таблицею нижче, без
ручного перенесення.

Кодування координат:

```
WHO:    ME → 10,    WE → 11,    YOU → 01,    THEY → 00
WHERE:  EAST → 10,  SOUTH → 11, WEST → 01,   NORTH → 00
WHEN:   SPRING → 10, SUMMER → 11, AUTUMN → 01, WINTER → 00
```

---

```
№   Гексаграма  Біти     WHO    WHERE   WHEN
01  ䷀           111111   WE     SOUTH   SUMMER
02  ䷁           000000   THEY   NORTH   WINTER
03  ䷂           100010   ME     NORTH   SPRING
04  ䷃           010001   YOU    NORTH   AUTUMN
05  ䷄           111010   WE     EAST    SPRING
06  ䷅           010111   YOU    WEST    SUMMER
07  ䷆           010000   YOU    NORTH   WINTER
08  ䷇           000010   THEY   NORTH   SPRING
09  ䷈           111011   WE     EAST    SUMMER
10  ䷉           110111   WE     WEST    SUMMER
11  ䷊           111000   WE     EAST    WINTER
12  ䷋           000111   THEY   WEST    SUMMER
13  ䷌           101111   ME     SOUTH   SUMMER
14  ䷍           111101   WE     SOUTH   AUTUMN
15  ䷎           001000   THEY   EAST    WINTER
16  ䷏           000100   THEY   WEST    WINTER
17  ䷐           100110   ME     WEST    SPRING
18  ䷑           011001   YOU    EAST    AUTUMN
19  ䷒           110000   WE     NORTH   WINTER
20  ䷓           000011   THEY   NORTH   SUMMER
21  ䷔           100101   ME     WEST    AUTUMN
22  ䷕           101001   ME     EAST    AUTUMN
23  ䷖           000001   THEY   NORTH   AUTUMN
24  ䷗           100000   ME     NORTH   WINTER
25  ䷘           100111   ME     WEST    SUMMER
26  ䷙           111001   WE     EAST    AUTUMN
27  ䷚           100001   ME     NORTH   AUTUMN
28  ䷛           011110   YOU    SOUTH   SPRING
29  ䷜           010010   YOU    NORTH   SPRING
30  ䷝           101101   ME     SOUTH   AUTUMN
31  ䷞           001110   THEY   SOUTH   SPRING
32  ䷟           011100   YOU    SOUTH   WINTER
33  ䷠           001111   THEY   SOUTH   SUMMER
34  ䷡           111100   WE     SOUTH   WINTER
35  ䷢           000101   THEY   WEST    AUTUMN
36  ䷣           101000   ME     EAST    WINTER
37  ䷤           101011   ME     EAST    SUMMER
38  ䷥           110101   WE     WEST    AUTUMN
39  ䷦           001010   THEY   EAST    SPRING
40  ䷧           010100   YOU    WEST    WINTER
41  ䷨           110001   WE     NORTH   AUTUMN
42  ䷩           100011   ME     NORTH   SUMMER
43  ䷪           111110   WE     SOUTH   SPRING
44  ䷫           011111   YOU    SOUTH   SUMMER
45  ䷬           000110   THEY   WEST    SPRING
46  ䷭           011000   YOU    EAST    WINTER
47  ䷮           010110   YOU    WEST    SPRING
48  ䷯           011010   YOU    EAST    SPRING
49  ䷰           101110   ME     SOUTH   SPRING
50  ䷱           011101   YOU    SOUTH   AUTUMN
51  ䷲           100100   ME     WEST    WINTER
52  ䷳           001001   THEY   EAST    AUTUMN
53  ䷴           001011   THEY   EAST    SUMMER
54  ䷵           110100   WE     WEST    WINTER
55  ䷶           101100   ME     SOUTH   WINTER
56  ䷷           001101   THEY   SOUTH   AUTUMN
57  ䷸           011011   YOU    EAST    SUMMER
58  ䷹           110110   WE     WEST    SPRING
59  ䷺           010011   YOU    NORTH   SUMMER
60  ䷻           110010   WE     NORTH   SPRING
61  ䷼           110011   WE     NORTH   SUMMER
62  ䷽           001100   THEY   SOUTH   WINTER
63  ䷾           101010   ME     EAST    SPRING
64  ䷿           010101   YOU    WEST    AUTUMN
```

---

## Архетипи, застосовані в аналізі Гомера

Підмножина гексаграм, на яку спирається
[`iliad-odyssey-topos.md`](iliad-odyssey-topos.md). Значення
звірені з таблицею вище.

```
01  ䷀  111111  WE-SOUTH-SUMMER     — Агамемнон / Троя на зеніті
02  ䷁  000000  THEY-NORTH-WINTER   — розпорошеність, Циклоп, колапс
21  ䷔  100101  ME-WEST-AUTUMN      — Одіссей, мандри
22  ䷕  101001  ME-EAST-AUTUMN      — смерть Патрокла
24  ䷗  100000  ME-NORTH-WINTER     — Пенелопа, очікування / атрактор Ахілла
26  ䷙  111001  WE-EAST-AUTUMN      — ахейський тиск під Троєю
36  ䷣  101000  ME-EAST-WINTER      — темрява перед колапсом Трої
37  ䷤  101011  ME-EAST-SUMMER      — гнів Ахілла
48  ䷯  011010  YOU-EAST-SPRING     — Афіна-наставниця / перевірка лука
55  ䷶  101100  ME-SOUTH-WINTER     — помста Ахілла
60  ䷻  110010  WE-NORTH-SPRING     — замикання топосу Одіссеї
63  ䷾  101010  ME-EAST-SPRING      — «вже завершено» (повернення)
64  ䷿  010101  YOU-WEST-AUTUMN     — «ще не завершено» (відкритий цикл)
```

> **Примітка щодо виправлення.** У початковій версії цього файлу
> кілька гексаграм (зокрема №3, 11, 15, 36, 55, 60, 63, 64 та інші)
> мали неправильно декодовані значення WHERE/WHEN через ручну
> помилку перенесення з бітового коду. Поточна версія перегенерована
> програмно безпосередньо з канонічних 6-бітних кодів і кодової
> таблиці WHO/WHERE/WHEN, що виключає розбіжності такого роду.
