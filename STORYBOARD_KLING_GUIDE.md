# 🎬 Производственная библия, раскадровка (90 сек) и промпты для Kling AI
**Проект:** Новогодний ролик об открытии трёх аудиовизуальных центров Яковлевского муниципального округа (Дмитриевка · Алексеевка · Стрелецкое)  
**Хронометраж:** ровно **90 секунд (0:00–1:30)** *(с встроенной картой округа на 0:33–0:41 и пересчитанным сдвигом «эффекта домино»)*  
**Формат:** 16:9, игровое кино (live-action photorealism, ARRI Alexa 35mm look)

---

## 1. Единый визуальный стиль (Style Bible)

Чтобы все кадры в **Kling AI** (и при догенерации кадров в **Nano Banana**) выглядели как один цельный фильм, соблюдаем единый канон:
- **Сеттинг:** Современное, ухоженное российское село (Белгородская область / Яковлевский округ). НЕ сказочная изба XIX века — реальные кирпичные и облицованные дома в 1–1,5 этажа, крыши из металлочерепицы, пластиковые окна, заборы из профнастила и кирпичных столбов, расчищенная заснеженная дорога, современные уличные фонари с тёплым светом, аккуратные обновлённые сельские Дома культуры (клубы).
- **Интерьеры по российскому канону:**
  - *Кухня:* светлые современные шкафы, фартук-плитка, пластиковое окно со снежинками и гирляндой-шторой, салат оливье в стеклянной миске, свежий огурец, горошек, мандарины.
  - *Детский сад:* классический российский музыкальный зал — белые шторы, экраны на батареях, пианино, украшенная ёлка, детские деревянные стульчики вдоль стен.
  - *Сельский магазин:* стеклянная входная дверь с табличкой «ОТКРЫТО» / «СКОРО ВЕРНУСЬ», колокольчик и мишура над дверью, полки и прилавок.
  - *Аудиовизуальный центр:* современный уютный камерный зал сельского ДК — деревянные акустические рейки, тёмно-синие кресла, большой проекционный экран и потолочный проектор.
- **Персонажи по российскому канону:**
  - *Дед Мороз* — длинная бордово-красная бархатная/парчовая шуба с серебристым морозным орнаментом, белая меховая оторочка, красная шапка с мехом, пышная белая борода.
  - *Две Снегурочки* — нежно-голубые бархатные/парчовые шубки с серебряными снежинками и белым мехом; у первой — жемчужный кокошник и светлая коса, у второй — голубая шапочка с мехом и русая коса.
  - *Участковый* — современная зимняя форма российской полиции (тёмно-синий бушлат с шевронами, зимняя шапка-ушанка с кокардой).
- **Свет и цветокоррекция:** контраст чистого прохладного зимнего голубого снега / сумерек (`blue hour`) и тёплого золотисто-янтарного света (`2700K–3200K`) из окон, фонарей, гирлянд и экранов.

---

## 2. Готовые файлы и библиотека `@Elements` для Kling AI

Все базовые референсы (персонажи, здания, интерьеры, 6 фаз карты округа, экраны MAX и финальная заставка) уже сохранены и разложены по папкам:

### 2.1. Индивидуальные `@Elements` (`00_references/kling_elements/`)
> 💡 **Как использовать в Kling AI (Multi-Elements / Subject & Scene Reference):** загружайте нужных персонажей и локации в слоты **Elements** (обозначая их в промпте как `@Element1`, `@Element2`, `@Element3` — или выбирая в интерфейсе Kling). Так лица, одежда и архитектура останутся **идентичными** во всех сценах 90-секундного ролика!

| Обозначение | Файл | Что внутри |
|---|---|---|
| **@DedMoroz** | `00_references/kling_elements/elem_char_ded_moroz.jpg` | Дед Мороз (красная шуба, серебряный орнамент, шапка, борода) |
| **@Snegurochka1** | `00_references/kling_elements/elem_char_snegurochka_1_kokoshnik.jpg` | Снегурочка №1 (голубая шубка, кокошник, спокойная и уверенная) |
| **@Snegurochka2** | `00_references/kling_elements/elem_char_snegurochka_2_furcap.jpg` | Снегурочка №2 (голубая шубка, меховая шапочка, энергичная) |
| **@Policeman** | `00_references/kling_elements/elem_char_policeman.jpg` | Участковый в зимней форме полиции РФ |
| **@Cleaner** | `00_references/kling_elements/elem_char_cleaner.jpg` | Уборщица в бирюзовом рабочем фартуке поверх свитера со шваброй |
| **@HostessGoat** | `00_references/kling_elements/elem_char_hostess_and_goat.jpg` | Хозяйка в зимнем пуховике + пушистая белая коза |
| **@ManKitchen** | `00_references/kling_elements/elem_char_man_kitchen.jpg` | Мужчина в клетчатой рубашке (сцена с огурцом и оливье) |
| **@Shopkeeper** | `00_references/kling_elements/elem_char_shopkeeper.jpg` | Продавщица сельского магазина в бордовом фартуке |
| **@ClubDmitrievka** | `00_references/kling_elements/elem_loc_club_dmitrievka.jpg` | Сельский клуб — Дмитриевка (1-этажный, бежевый + кирпич, гирлянда) |
| **@ClubAlekseyevka** | `02_secret_op_18_33/shot_02_02b_club_alekseyevka.jpg` *(полный 16:9)* и `00_references/kling_elements/elem_loc_club_alekseyevka.jpg` | Сельский клуб — Алексеевка (2-этажный отремонтированный ДК + ёлка) |
| **@ClubStreletskoye** | `00_references/kling_elements/elem_loc_club_streletskoye.jpg` | Сельский клуб — Стрелецкое (современный бело-деревянный фасад) |

### 2.2. Полные 16:9 локации и групповые референсы (`00_references/`)
- `00_references/chars/ref_char_ded_moroz_and_snegurochkas.jpg` — трио вместе в фойе сельского ДК
- `00_references/chars/ref_char_policeman_and_cleaner.jpg` — участковый и уборщица
- `00_references/chars/ref_char_villagers_and_goat.jpg` — хозяйка с козой, мужчина на кухне, продавщица
- `00_references/locations/ref_loc_modern_village_street.jpg` — заснеженная улица современного российского села в сумерках (готовый **Start Frame** для 0:00!)
- `00_references/locations/ref_loc_three_village_clubs.jpg` — три клуба рядом (единая архитектура и освещение)
- `00_references/locations/ref_loc_village_yard.jpg` — современный сельский двор с забором из профнастила, деревянной калиткой с металлическим засовом и сараем
- `00_references/locations/ref_loc_russian_kitchen.jpg` — современная российская кухня с оливье, огурцом и мандаринами
- `00_references/locations/ref_loc_kindergarten_hall.jpg` — музыкальный зал детского сада с ёлкой и пианино
- `00_references/locations/ref_loc_village_shop.jpg` — интерьер сельского магазина с дверью, колокольчиком и табличкой «ОТКРЫТО»
- `00_references/locations/ref_loc_av_center_hall.jpg` — зал современного сельского аудиовизуального центра с экраном и проектором

### 2.3. Готовая серия реалистичной карты округа (`03_map_33_41/`) — 6 кадров (без кругов, живой свет и гирлянды из центра!)
> 🔥 **Главное преимущество:** все 6 кадров карты построены на **одной и той же** фотореалистичной зимней аэрофотосъёмке (без лишнего текста, компаса, иконок, новогодних надписей и искусственных кругов). Тёплый золотистый свет и огни гирлянд (точно в цвет границы округа!) органично разгораются **из центра каждого села** по улицам, домам и дорогам, соединяющим сёла!

1. `03_map_33_41/map_00_dark_unlit.jpg` — тёмный зимний вид сверху, контур округа только-только проступает.
2. `03_map_33_41/map_01_contour_base.jpg` — чёткий золотистый контур Яковлевского округа проступил по периметру, сёла ещё спокойны.
3. `03_map_33_41/map_02_beacon1_dmitrievka.jpg` — из центра **Дмитриевки (слева)** разгорается тёплый золотой свет и огни гирлянд по улицам и домам.
4. `03_map_33_41/map_03_beacon2_alekseyevka.jpg` — золотой свет бежит гирляндой по дороге и зажигает из центра **Алексеевку (сверху в центре)**.
5. `03_map_33_41/map_04_beacon3_all_pulsing.jpg` — свет доходит по дороге до **Стрелецкого (справа)** — все три села и соединяющие их дороги сияют тёплыми золотыми гирляндами!
6. `03_map_33_41/map_05_zoom_transition.jpg` — кинематографичный наезд (zoom-in) на освещённый гирляндами центр Дмитриевки для перехода `0:38–0:41` к кадрам на земле!

### 2.4. Вспомогательная графика (`02_secret_op_18_33/` и `06_finale_77_90/`)
- `02_secret_op_18_33/ui_max_screen_01_read3.jpg` — чистый экран чата MAX («Прочитали: 3 человека») для наложения на экран телефона на монтаже или как референс.
- `02_secret_op_18_33/ui_max_screen_02_read20.jpg` — обновлённый экран MAX («Прочитали: 20 человек (+17)» + быстрые ответы жителей).
- `06_finale_77_90/shot_06_06_title_card.jpg` — обновлённая киношная финальная заставка 1920×1080 в стиле премиального российского проката (золотая объёмная типографика Cormorant, мягкое зимнее боке, без лишних точек и пробелов: «НОВОГОДНЕЕ ЧУДО УЖЕ РЯДОМ» / «Дмитриевка, Алексеевка, Стрелецкое»).

---

## 3. Обновлённая посекундная раскадровка (ровно 90 секунд)

| Время | Длит. | Блок / Сцена | Кадр и действие | Звук / Диктор / Реплика |
|---|---|---|---|---|
| **0:00–0:03** | 3 с | **1.1** Тихое село | Общий план заснеженной улицы современного российского села. Дым из труб, мягкий свет в окнах. | Спокойная новогодняя музыка. Диктор: *«В трёх сёлах жизнь шла своим чередом...»* |
| **0:03–0:06** | 3 с | **1.2** Снеговик | Дети лепят снеговика у современного сельского дома. Один старательно водружает морковку, второй поправляет шарф. | Детский смех, скрип снега. |
| **0:06–0:09** | 3 с | **1.3** Детский сад | Репетиция новогоднего утренника в музыкальном зале. Малыши в костюмах снежинок и зайцев танцуют, один «заяц» танцует не в ту сторону. Воспитательница мягко направляет его. | Музыка утренника. |
| **0:09–0:12** | 3 с | **1.4** Участковый | Участковый идёт по заснеженной сельской улице. Достаёт телефон, читает короткое уведомление, улыбается. | Звук уведомления, скрип шагов. |
| **0:12–0:15** | 3 с | **1.5** Побег козы | Хозяйка во дворе отворачивается на секунду. Белая коза сама носом открывает металлический засов и бодро уходит за калитку. | Скрип засова, блеяние. Диктор: *«Кто-то занимался хозяйством...»* |
| **0:15–0:18** | 3 с | **1.6** Один огурец | Современная кухня. Мужчина отрезает ровно один кружочек огурца, торжественно кладёт его в оливье и откладывает нож. | Один выразительный стук ножа, пауза. Диктор: *«Кто-то готовился к празднику...»* |
| **0:18–0:21** | 3 с | **2.1** Уборщица | Уборщица моет пол в клубе, ставит табличку «Осторожно, мокрый пол», делает шаг, комично и безопасно скользит и садится на заранее положенный мягкий коврик. | Скользящий звук, короткий комичный акцент. Диктор: *«Но в этом году новогоднее чудо решило выйти за пределы привычного мешка с подарками.»* |
| **0:21–0:24** | 3 с | **2.2** Три клуба | Три быстрых кадра по 1 сек: двери трёх сельских клубов (Дмитриевка, Алексеевка, Стрелецкое). Внутри поочерёдно вспыхивает тёплый золотой свет. | Музыка становится загадочной. |
| **0:24–0:27** | 3 с | **2.3** Мешок и проектор | Дед Мороз в клубе торжественно открывает красный мешок и пытается запихнуть туда современный проектор — боком, перевернув, слегка придавив. Безуспешно. | Шуршание мешка, комичный звук неудачи. |
| **0:27–0:29** | 2 с | **2.4** Снегурочка решает | Первая Снегурочка невозмутимо подходит, одним спокойным движением достаёт проектор из мешка и ставит рядом. Дед Мороз смотрит с уважением. | Короткий звук волшебства. |
| **0:29–0:31** | 2 с | **2.5** Отправка в MAX | Вторая Снегурочка берёт телефон, первая заглядывает через плечо. Отправляет в MAX: *«Сегодня открытие аудиовизуального центра! Ждём всех!»* | Звук отправки сообщения. |
| **0:31–0:33** | 2 с | **2.6** Счётчик прочитавших | Крупный план телефона и лица второй Снегурочки: *«Пока трое… О, уже двадцать!»* Дед Мороз довольно кивает на фоне. | Несколько быстрых уведомлений подряд. |
| **0:33–0:38** | 5 с | **3.1** Карта округа *(НОВЫЙ)* | Реалистичная зимняя ночная карта Яковлевского округа (вид сверху). Проступает золотистый контур. **По очереди** загораются 3 золотистых огонька с расходящимися световыми волнами: **1) Дмитриевка → 2) Алексеевка → 3) Стрелецкое**. Все 3 точки пульсируют в едином ритме. | Три волшебных звуковых акцента. Диктор: *«И вот новогодняя весть разлетается по всему округу. Три села. Три новых центра. Одно большое событие!»* |
| **0:38–0:41** | 3 с | **3.2** Переход к сёлам *(НОВЫЙ)* | Стремительный зум-влет от светящейся точки на карте к реальным кадрам трёх сёл. Жители на улицах и дома получают уведомления на телефоны и начинают собираться. | Музыка набирает энергичный темп. |
| **0:41–0:43.5** | 2.5 с | **4.1** Коза ждёт у калитки | Хозяйка выходит во двор, видит открытый засов. Коза уже невозмутимо стоит у калитки и смотрит на неё. Хозяйка показывает козе телефон с сообщением и жестом зовёт за собой. | Блеяние, музыкальный акцент. |
| **0:43.5–0:46** | 2.5 с | **4.2** Крышка на оливье | Кухня. Мужчина смотрит на одинокий кружочек огурца в салате, на телефон, снова на огурец. Решительно захлопывает салат крышкой и уходит. | Чёткий щелчок крышки. |
| **0:46–0:48.5** | 2.5 с | **4.3** Сборы в детсаду | Воспитательница завершает репетицию. Дети радостно надевают куртки и шапки, родители помогают. Один «заяц» остаётся в заячьих ушках прямо поверх зимней шапки. | Детский смех. |
| **0:48.5–0:51** | 2.5 с | **4.4** Участковый идёт в клуб | Участковый дочитывает сообщение, широко улыбается, поправляет шапку и уверенным шагом направляется к сельскому клубу. | Уверенные шаги по снегу. |
| **0:51–0:53.5** | 2.5 с | **4.5** Уборщица с табличкой | Уборщица бодро встаёт с мягкого коврика, смотрит на жёлтую табличку «Осторожно, мокрый пол», подхватывает её с собой и уходит. | Комичный короткий музыкальный акцент. |
| **0:53.5–0:56** | 2.5 с | **4.6** «Скоро вернусь» | Продавщица в сельском магазине переворачивает табличку на стеклянной двери на «Скоро вернусь», закрывает дверь и спешит за кадр. | Звон колокольчика над дверью. |
| **0:56–0:59** | 3 с | **4.7** Все выходят из домов | Быстрый монтаж: жители выходят из калиток современных домов, застёгивают куртки, зовут соседей, машут руками на заснеженной улице. | Музыка ускоряется. |
| **0:59–1:02** | 3 с | **4.8** Путь к трём клубам | Три параллельных кадра (Дмитриевка, Алексеевка, Стрелецкое): жители семьями идут к ярко освещённым дверям своих клубов. | Диктор: *«Оказывается, есть новости, ради которых можно отложить даже самые важные дела. Ну, почти все!»* |
| **1:02–1:04.5** | 2.5 с | **5.1** Открытие Дмитриевки | Стеклянные двери клуба в Дмитриевке распахиваются. Первые радостные посетители входят в тёплый светлый холл. | Музыкальный подъём. |
| **1:04.5–1:07** | 2.5 с | **5.2** Луч проектора | Алексеевка. Включается потолочный проектор. Красивый плотный луч света с пылинками прорезает затемнённый зал. | Звук включения техники. |
| **1:07–1:09.5** | 2.5 с | **5.3** Зал в Стрелецком | Стрелецкое. Жители занимают места в уютном современном зале, дети с любопытством смотрят на большой экран. | Приглушённые голоса, детское *«Ух ты!»*. |
| **1:09.5–1:13** | 3.5 с | **5.4** Свет космоса на лицах | Крупные планы лиц: ребёнок удивлённо открывает рот, пожилой человек тепло улыбается, родители переглядываются. На лицах переливаются отражения космоса, северного сияния и звёздного неба. | Диктор: *«Три села. Три новых пространства. И целый мир впечатлений, который теперь рядом.»* |
| **1:13–1:17** | 4 с | **5.5** Три зала вместе | Параллельный монтаж трёх центров: зрители смотрят на большой экран с космосом и природой, улыбаются, показывают друг другу. | Диктор: *«Здесь технологии помогают встречаться, удивляться и открывать новое вместе.»* |
| **1:17–1:20.5** | 3.5 с | **6.1** Общий снимок | Общий план зала со счастливыми лицами зрителей в мягком свете экрана. Камера плавно отъезжает назад, как фотограф перед общим снимком. | Музыка становится тёплой и душевной. |
| **1:20.5–1:22** | 1.5 с | **6.2** Стоп-кадр Polaroid | Кадр замирает. Вспышка, вокруг кадра появляется тонкая белая рамка моментальной фотографии. | Щелчок затвора фотоаппарата. |
| **1:22–1:24.5** | 2.5 с | **6.3** Печать снимка | Моментальная фотография выезжает из компактного принтера. Крупный план: рука Деда Мороза (в красном рукаве с белым мехом) бережно берёт снимок. | Звук печати фотографии. |
| **1:24.5–1:26.5** | 2 с | **6.4** Снимок в карман | Дед Мороз аккуратно убирает фотографию за отворот/в нагрудный карман шубы и с тёплой улыбкой поднимает глаза прямо в камеру. | Короткая музыкальная пауза. |
| **1:26.5–1:28.5** | 2 с | **6.5** Снятие грима | Дед Мороз снимает бороду и шапку, две Снегурочки снимают кокошник, шапочку и парики. Перед нами — три реальных заведующих сельскими клубами. Они улыбаются и подмигивают! | Комичный тёплый музыкальный акцент. |
| **1:28.5–1:30** | 1.5 с | **6.6** Финальная заставка | Появляется заставка: **«НОВОГОДНЕЕ ЧУДО УЖЕ РЯДОМ»**, ниже: *«Дмитриевка · Алексеевка · Стрелецкое»*. | Диктор: *«Новогоднее чудо уже рядом! С Новым годом!»* |

---

## 4. Как правильно генерировать видео в Kling AI (до 60 сек, Start/End & `@Elements`)

В **Kling AI (2.1 / 2.6 / Omni / Multi-Elements)** лучше всего использовать **два режима**:
1. **Start Frame + End Frame (Frames to Video)** — идеально для **Карты (`0:33–0:41`)**, смены освещения клубов (`0:21–0:24`) и плавных переходов. Камера и объекты не разваливаются.
2. **Multi-Elements / Reference-to-Video (`@Element1`, `@Element2`, `@Scene`)** — идеально для всех игровых сцен с персонажами! В Kling AI вы можете загрузить сразу **до 3–4 референсов** (например: `@HostessGoat` + `ref_loc_village_yard.jpg`) и описать действие — Kling соберёт сцену с **точным сохранением лица, одежды и локации** без необходимости сначала делать 100 промежуточных картинок!
3. **Совет по мульти-шотам (длинные клипы 10–60 сек):** если вы объединяете 2–3 соседние сцены в один мульти-шот Kling (например, **Сцены 2.3 + 2.4 + 2.5 + 2.6** с Дедом Морозом и Снегурочками внутри клуба в один 10-секундный клип со сменой планов), обязательно прикрепите сразу все 3 элемента (`@DedMoroz`, `@Snegurochka1`, `@Snegurochka2`) и `ref_loc_av_center_hall.jpg` — тогда костюмы и лица на 100% совпадут во всех 4 склейках!

> ⚠️ **Важно про кириллицу в видео:** Kling AI плохо рисует мелкий русский текст в движении (таблички «Осторожно, мокрый пол», «Скоро вернусь», текст в чате MAX). В промптах ниже для табличек предусмотрен чистый ракурс, а для экрана телефона MAX мы уже сделали готовые чёткие PNG/JPG экраны (`ui_max_screen_01_read3.jpg` и `ui_max_screen_02_read20.jpg`), которые за 30 секунд накладываются через Corner Pin / маску в CapCut или Premiere Pro!

---

## 5. Готовые промпты для Kling AI (по всем 24 сценам)

### Блок 1. Ничего не предвещало… (0:00–0:18)

#### Сцена 1.1 (`0:00–0:03`) — Общий план заснеженного села
- **Режим Kling:** `Image-to-Video` (Start Frame)
- **Start Frame:** `00_references/locations/ref_loc_modern_village_street.jpg`
- **Промпт для Kling AI:**
```text
Slow smooth cinematic aerial drone glide forward down the quiet snow-covered modern Russian village street at blue-hour winter twilight. Soft white chimney smoke drifts gently upward from the brick houses into the crisp winter sky, faint snowflakes drift slowly in the warm amber glow of streetlamps and glowing house windows. Peaceful cozy New Year's Eve atmosphere, realistic 35mm live-action cinema, steady camera movement, natural film grain.
```

#### Сцена 1.2 (`0:03–0:06`) — Дети лепят снеговика
- **Режим Kling:** `Reference / Elements` (прикрепите `ref_loc_modern_village_street.jpg` как фон-локацию `@Scene`)
- **Промпт для Kling AI:**
```text
Cinematic live-action medium shot on the snowy front yard of a modern brick Russian house matching @Scene during soft winter afternoon light. Two cheerful Russian children (a 7-year-old boy and 6-year-old girl in realistic modern winter snowsuits, knit pom-pom hats and mittens) are finishing a snowman. The boy carefully pushes an orange carrot nose onto the snowman's face with focused concentration while the girl happily wraps and adjusts a striped knitted scarf around its neck. Rosy cheeks, natural joyful laughter, puffs of winter breath in the crisp air, ARRI Alexa 35mm cinema realism, gentle handheld camera push-in.
```

#### Сцена 1.3 (`0:06–0:09`) — Детский сад, репетиция утренника
- **Режим Kling:** `Image-to-Video / Reference` (Start Frame / `@Scene`: `00_references/locations/ref_loc_kindergarten_hall.jpg`)
- **Промпт для Kling AI:**
```text
Cinematic live-action medium-wide shot inside the Russian kindergarten music hall @Scene with the glowing decorated New Year fir tree. Six adorable 4-year-old Russian preschoolers in classic matinee costumes — girls in white sparkly snowflake dresses and boys in plush white bunny costumes with tall soft ears — dance in a cheerful rehearsal line. One little boy in a bunny costume enthusiastically dances facing the wrong direction, out of sync. A warm smiling 35-year-old female Russian kindergarten teacher gently steps in, bends down, and softly turns the little bunny boy toward the right direction with a kind smile. Warm natural daylight through windows, 35mm Russian family movie look, smooth camera tracking.
```

#### Сцена 1.4 (`0:09–0:12`) — Участковый на улице
- **Режим Kling:** `Multi-Elements` (`@Element1`: `elem_char_policeman.jpg`, `@Scene`: `ref_loc_modern_village_street.jpg`)
- **Промпт для Kling AI:**
```text
Cinematic live-action medium tracking shot of @Element1 (the friendly Russian village police officer in his navy winter uniform and ushanka) walking calmly along the snowy modern Russian village street @Scene. He pulls a smartphone out of his jacket pocket, glances at a notification on the screen, stops mid-stride, re-reads it with amused surprise, breaks into a warm genuine smile, and turns to change direction. Authentic crisp winter snow, warm lit brick houses in soft bokeh background, 35mm live-action cinema.
```

#### Сцена 1.5 (`0:12–0:15`) — Коза сама открывает засов и уходит
- **Режим Kling:** `Multi-Elements` (`@Element1`: `elem_char_hostess_and_goat.jpg`, `@Scene`: `ref_loc_village_yard.jpg`)
- **Промпт для Kling AI:**
```text
Cinematic live-action comedic shot inside the snowy modern Russian village courtyard @Scene. In the background near the brick shed, the woman from @Element1 turns her back for a second to adjust a feed bucket. In the foreground by the wooden gate in the green metal fence, the clever fluffy white goat from @Element1 lifts its head, deftly nudges open the metal sliding latch on the wooden gate with its nose, pushes the gate ajar, and trots briskly and confidently out through the gate onto the snowy street. Crisp natural winter daylight, realistic animal motion, smooth camera pan following the goat escaping, 35mm Russian comedy film look.
```

#### Сцена 1.6 (`0:15–0:18`) — Кухня, ровно один кружочек огурца
- **Режим Kling:** `Multi-Elements` (`@Element1`: `elem_char_man_kitchen.jpg`, `@Scene`: `ref_loc_russian_kitchen.jpg`)
- **Промпт для Kling AI:**
```text
Cinematic live-action medium close-up inside the cozy modern Russian kitchen @Scene. @Element1 stands at the table with a wooden cutting board, kitchen knife, fresh green cucumber, and the glass bowl of Olivier salad. With comical solemn focus, he slices exactly ONE neat round slice of green cucumber with a single crisp chop, delicately picks up that single cucumber slice and places it ceremoniously right on top of the salad bowl, sets the knife down neatly on the board, and steps away out of frame. Warm cozy kitchen lighting, snowy window with snowflakes and fairy lights behind him, ARRI Alexa 35mm film realism.
```

---

### Блок 2. Секретная операция (0:18–0:33)

#### Сцена 2.1 (`0:18–0:21`) — Уборщица комично и безопасно садится на мягкий коврик
- **Режим Kling:** `Multi-Elements` (`@Element1`: `elem_char_cleaner.jpg`, `@Scene`: `ref_loc_av_center_hall.jpg` или холл ДК)
- **Промпт для Kling AI:**
```text
Cinematic live-action lighthearted comedic medium-wide shot inside a renovated modern Russian village House of Culture hallway with glossy clean floor. @Element1 (the friendly village cleaner woman in her teal work smock) finishes mopping, places a yellow folding wet-floor caution sign down, takes one careful step, comically loses her footing in a safe exaggerated cartoon-like slow slip, and lands safely and softly right onto a thick padded soft gymnastic mat already placed on the floor behind her. She sits on the soft mat looking comically surprised and amused, completely unhurt. Warm interior lighting, 35mm Russian family comedy cinema.
```

#### Сцена 2.2 (`0:21–0:24`) — Три быстрых кадра: двери трёх сельских клубов загораются светом
- **Режим Kling:** 3 коротких клипа по 1–2 сек (на монтаже режем ровно по 1 сек на каждый клуб!):
  - **2.2a Дмитриевка:** Start/Ref = `elem_loc_club_dmitrievka.jpg`
  - **2.2b Алексеевка:** Start/Ref = `02_secret_op_18_33/shot_02_02b_club_alekseyevka.jpg`
  - **2.2c Стрелецкое:** Start/Ref = `elem_loc_club_streletskoye.jpg`
- **Промпт для Kling AI (подходит для всех трёх клубов — меняем только входную картинку!):**
```text
Quick dramatic cinematic push-in shot of this modern Russian village House of Culture entrance at deep winter blue-hour twilight. Suddenly, bright warm golden interior lights snap ON inside behind the glass entrance doors and windows, flooding the snowy porch steps with an inviting magical golden glow as light snow drifts in the air. Mysterious intriguing New Year atmosphere, crisp 35mm cinema look, smooth fast dolly-in.
```

#### Сцены 2.3 + 2.4 (`0:24–0:29`) — Дед Мороз запихивает проектор в мешок → Снегурочка достаёт его одним движением
- **Режим Kling:** `Multi-Elements` — удобно сгенерировать **одним 5-секундным клипом**!
  - `@Element1`: `elem_char_ded_moroz.jpg`
  - `@Element2`: `elem_char_snegurochka_1_kokoshnik.jpg`
  - `@Scene`: `ref_loc_av_center_hall.jpg`
- **Промпт для Kling AI (5s clip):**
```text
Cinematic live-action comedy medium shot inside the modern renovated village audiovisual hall @Scene. First, @Element1 (canonical Russian Ded Moroz in his deep red silver-embroidered coat and white beard) solemnly opens a big red velvet gift sack and comically struggles to stuff a large modern black digital cinema projector inside — turning it sideways, flipping it, gently pressing down, looking puzzled because it doesn't fit. Then @Element2 (Snegurochka in her light blue coat and pearl kokoshnik) calmly walks into frame completely deadpan, smoothly lifts the projector out of the sack in one effortless graceful motion, and sets it neatly on a table beside them. @Element1 looks at @Element2 with genuine comic awe and respect. Warm golden interior lighting, 35mm live-action Russian New Year film.
```

#### Сцены 2.5 + 2.6 (`0:29–0:33`) — Снегурочки отправляют сообщение в MAX и смотрят счётчик прочитавших
- **Режим Kling:** `Multi-Elements` — **один 5-секундный клип** (2 кадра на монтаже + наложение `ui_max_screen_01_read3.jpg` → `ui_max_screen_02_read20.jpg` на крупный план экрана)
  - `@Element1`: `elem_char_snegurochka_2_furcap.jpg`
  - `@Element2`: `elem_char_snegurochka_1_kokoshnik.jpg`
  - `@Element3`: `elem_char_ded_moroz.jpg`
  - `@Scene`: `ref_char_ded_moroz_and_snegurochkas.jpg`
- **Промпт для Kling AI (5s clip):**
```text
Cinematic live-action medium close-up inside the cozy renovated village House of Culture foyer @Scene. @Element1 (Snegurochka in the light blue fur-trimmed cap) holds a modern smartphone, typing and tapping send with an excited smile, while @Element2 (Snegurochka in the pearl kokoshnik) leans in looking over her shoulder. A second later @Element1 refreshes the phone screen, her eyes widen happily in joyful surprise as notifications light up her face, and she glances excitedly at @Element2. In the softly blurred background, @Element3 (Ded Moroz) nods with a warm satisfied smile. Authentic warm tungsten lighting, subtle New Year bokeh tree behind them, ARRI Alexa 35mm cinema.
```

---

### Блок 3. Карта Яковлевского округа — связующее звено (0:33–0:41) 🔥

> 🎯 **Самый точный способ собрать идеальную карту в Kling AI (последовательное зажигание огоньков 1 → 2 → 3!):**
> Используйте режим **Start Frame + End Frame** (3 коротких бесшовных клипа по ~2–3 сек, затем на монтаже ускорьте/подрежьте ровно под 5+3 = 8 секунд в такт 3 звуковым акцентам!). Поскольку базовое фото во всех файлах `map_00`…`map_05` идентично по пикселям, Kling анимирует **только свет, волны и плавный полёт камеры**, без «перетекания» домов и леса!

#### Клип 3.1a (`0:33–0:35`) — Проступание золотого контура → из центра Дмитриевки разгораются свет и гирлянды
- **Start Frame:** `03_map_33_41/map_00_dark_unlit.jpg`
- **End Frame:** `03_map_33_41/map_02_beacon1_dmitrievka.jpg` *(опционально: сначала `map_00 -> map_01`, затем `map_01 -> map_02` для максимального контроля)*
- **Промпт для Kling AI:**
```text
Ultra-photorealistic aerial twilight VFX shot of a snow-covered Russian rural district from high altitude. The camera holds almost completely steady with only an imperceptible slow hover. First, the warm golden-amber light line smoothly illuminates the outer district boundary across the snowy terrain. Next, warm golden light and twinkling festive street garlands ignite organically from the very center of the left village (Dmitrievka), spreading outward naturally house by house and street by street in the exact same warm golden-amber color as the border. No geometric rings or circles, zero text, zero icons, pure photorealistic cinema VFX.
```

#### Клип 3.1b (`0:35–0:38`) — По очереди по дорогам загораются Алексеевка → Стрелецкое → тёплое сияние трёх сёл
- **Start Frame:** `03_map_33_41/map_02_beacon1_dmitrievka.jpg`
- **Mid Reference (если доступно) / Промежуточный шаг:** `03_map_33_41/map_03_beacon2_alekseyevka.jpg`
- **End Frame:** `03_map_33_41/map_04_beacon3_all_pulsing.jpg`
- **Промпт для Kling AI:**
```text
Ultra-photorealistic aerial twilight VFX continuation on the exact same snowy Russian rural district map. Strictly sequentially — NOT simultaneously: first, warm golden garland lights stream organically along the real snowy road from Dmitrievka up to ignite the center of the upper-center village (Alekseyevka), spreading festive warm golden window and street lights outward from its center; next, the golden road garland flows right to ignite the center of the right village (Streletskoye), lighting up its streets and houses outward. All three villages and their connecting roads shimmer warmly in unified golden holiday radiance matching the border color. No artificial rings or circles, locked steady aerial perspective, zero text, photorealistic cinema VFX.
```

#### Клип 3.2 (`0:38–0:41`) — Плавный влёт от карты к реальным кадрам трёх сёл
- **Start Frame:** `03_map_33_41/map_04_beacon3_all_pulsing.jpg`
- **End Frame:** `03_map_33_41/map_05_zoom_transition.jpg` *(а следом быстрый склей-переход на `ref_loc_modern_village_street.jpg`!)*
- **Промпт для Kling AI:**
```text
Dynamic smooth cinematic aerial camera dive and fast zoom-in plunging smoothly from the high-altitude glowing winter district map straight down toward the radiant golden glowing village on the left, transitioning seamlessly through crisp winter night air and softly glowing golden light particles into real ground-level snowy village rooftops and warm glowing house windows. Smooth exhilarating motion, realistic drone descent, ARRI Alexa cinema look.
```

---

### Блок 4. Эффект домино (0:41–1:02)

#### Сцена 4.1 (`0:41–0:43.5`) — Хозяйка показывает козе телефон у калитки
- **Режим Kling:** `Multi-Elements` (`@Element1`: `elem_char_hostess_and_goat.jpg`, `@Scene`: `ref_loc_village_yard.jpg`)
- **Промпт для Kling AI:**
```text
Cinematic live-action comedic medium shot in the snowy Russian courtyard @Scene. The homemaker woman from @Element1 walks back into the yard, notices the wooden gate standing wide open, and spots her fluffy white goat from @Element1 already standing patiently right outside the open gate staring back at her with deadpan dignity. Smiling in amusement, the woman holds up her smartphone showing the message to the goat and gestures with her hand inviting the goat to come along with her. Realistic winter breath, natural snow, 35mm Russian comedy film.
```

#### Сцена 4.2 (`0:43.5–0:46`) — Мужчина решительно накрывает оливье крышкой
- **Режим Kling:** `Multi-Elements` (`@Element1`: `elem_char_man_kitchen.jpg`, `@Scene`: `ref_loc_russian_kitchen.jpg`)
- **Промпт для Kling AI:**
```text
Cinematic live-action comedic medium shot in the cozy modern Russian kitchen @Scene. @Element1 looks down at the single lone green cucumber slice sitting on top of the Olivier salad bowl, glances at the notification on his smartphone in his hand, looks back at the lone cucumber slice, makes a decisive satisfied face, firmly snaps a clear lid over the glass salad bowl, and briskly walks out of frame toward the hallway. Warm cozy kitchen lighting, crisp 35mm live-action cinema.
```

#### Сцена 4.3 (`0:46–0:48.5`) — Детский сад: дети одеваются, заяц не снимает ушки
- **Режим Kling:** `Reference / Image-to-Video` (`@Scene`: `ref_loc_kindergarten_hall.jpg`)
- **Промпт для Kling AI:**
```text
Cinematic live-action warm comedy medium shot in the bright Russian kindergarten hallway/entrance adjacent to @Scene. Happy 4-year-old preschoolers are excitedly putting on colorful winter jackets and boots with smiling parents and the kindergarten teacher helping them zip up. In the foreground, the adorable little boy from rehearsal wears his warm winter puffer coat and knit winter beanie — while stubbornly keeping his tall plush white bunny ears headband perched right on top of his winter hat, grinning proudly. Joyful natural children's laughter, warm cozy indoor lighting, 35mm Russian cinema.
```

#### Сцена 4.4 (`0:48.5–0:51`) — Участковый улыбается и уверенно идёт к клубу
- **Режим Kling:** `Multi-Elements` (`@Element1`: `elem_char_policeman.jpg`, `@Scene`: `ref_loc_modern_village_street.jpg`)
- **Промпт для Kling AI:**
```text
Cinematic live-action medium shot of @Element1 (the friendly Russian village policeman in his winter uniform) on the snowy modern Russian village street @Scene at blue-hour twilight. He finishes reading his smartphone, breaks into a warm joyful grin, puts the phone into his pocket, straightens his winter police cap briskly with one hand, and strides purposefully down the snow-cleared street toward the glowing village club in the distance. Dynamic steady tracking camera, warm streetlamp glow on snow, 35mm cinema.
```

#### Сцена 4.5 (`0:51–0:53.5`) — Уборщица встаёт с коврика и забирает табличку с собой
- **Режим Kling:** `Multi-Elements` (`@Element1`: `elem_char_cleaner.jpg`)
- **Промпт для Kling AI:**
```text
Cinematic live-action comedic shot inside the bright renovated Russian village House of Culture corridor. @Element1 (the cheerful cleaner woman in her teal work smock) briskly stands up from the soft floor mat, checks her phone with a happy smile, glances down at the yellow folding wet-floor caution sign, folds it under her arm taking it along with her, and marches briskly out of frame with comic determination. Warm interior lighting, 35mm Russian comedy film.
```

#### Сцена 4.6 (`0:53.5–0:56`) — Продавщица переворачивает табличку «Скоро вернусь»
- **Режим Kling:** `Multi-Elements` (`@Element1`: `elem_char_shopkeeper.jpg`, `@Scene`: `ref_loc_village_shop.jpg`)
- **Промпт для Kling AI:**
```text
Cinematic live-action medium shot inside the neat modern Russian village grocery store @Scene looking toward the glass entrance door. @Element1 (the cheerful shopkeeper woman in her burgundy vest over a turtleneck, now throwing a winter coat over her shoulders) reaches up and briskly flips the hanging door sign on the glass door, pulls the glass door shut behind her making the small brass bell above the door ring gently, and hurries joyfully outside into the snowy blue-hour street out of frame. Crisp warm-vs-cool lighting, 35mm live-action cinema.
```

#### Сцена 4.7 (`0:56–0:59`) — Быстрый монтаж: жители выходят из домов и зовут соседей
- **Режим Kling:** `Image-to-Video` (Start Frame: `00_references/locations/ref_loc_modern_village_street.jpg`)
- **Промпт для Kling AI:**
```text
Energetic warm cinematic live-action montage shot along the snowy modern Russian village street at blue-hour twilight. Everyday Russian villagers — young families with children, an elderly couple, neighbors in modern winter puffer jackets and knit hats — step eagerly out of brick house gates, zipping up coats, waving excitedly to neighbors across the road, calling each other and joining together into happy festive groups heading down the warmly lit snowy street. Crisp frosty air, lively camera tracking, festive New Year anticipation, ARRI Alexa 35mm look.
```

#### Сцена 4.8 (`0:59–1:02`) — Три параллельных кадра: жители идут к своим клубам
- **Режим Kling:** 3 коротких клипа по 1 сек (используем те же 3 здания клубов для 100% преемственности с 0:21–0:24!):
  - **Дмитриевка:** `@Scene` = `elem_loc_club_dmitrievka.jpg`
  - **Алексеевка:** Start Frame = `02_secret_op_18_33/shot_02_02b_club_alekseyevka.jpg`
  - **Стрелецкое:** `@Scene` = `elem_loc_club_streletskoye.jpg`
- **Промпт для Kling AI (для каждого из трёх клубов):**
```text
Warm uplifting wide cinematic shot of this exact illuminated modern Russian village House of Culture at winter twilight. Happy everyday village families, parents holding children's hands, and elderly neighbors in realistic Russian winter coats walk joyfully across the snow-covered plaza up the glowing porch steps toward the warm bright glass entrance doors of the club. Golden light spills onto the snow, gentle snowfall in the twilight air, smooth cinematic dolly-in, 35mm film.
```

---

### Блок 5. Свет, камера, чудо! (1:02–1:17)

#### Сцена 5.1 (`1:02–1:04.5`) — Двери центра в Дмитриевке открываются
- **Режим Kling:** `Reference / Image-to-Video` (`@Scene`: `elem_loc_club_dmitrievka.jpg`)
- **Промпт для Kling AI:**
```text
Cinematic live-action medium-wide shot at the modern glass double entrance doors of the Dmitrievka village House of Culture @Scene. The glass doors swing wide open welcomingly from inside, spilling rich warm golden light onto the snow, as the first smiling village families and excited children step inside into the bright modern audiovisual center foyer. Uplifting festive emotion, smooth forward tracking shot entering with the guests, ARRI Alexa 35mm cinema.
```

#### Сцена 5.2 (`1:04.5–1:07`) — Алексеевка: включается проектор, луч света в зале
- **Режим Kling:** `Image-to-Video` (Start Frame: `00_references/locations/ref_loc_av_center_hall.jpg`)
- **Промпт для Kling AI:**
```text
Cinematic atmospheric shot inside the modern renovated village audiovisual hall. The ceiling overhead lights smoothly dim down to cozy darkness, and the sleek ceiling-mounted digital projector powers ON with a crisp lens flare, shooting a breathtaking volumetric beam of shimmering cinema light with tiny glowing dust motes right across the darkened wooden-slat hall toward the big projection screen. Magical awe-inspiring moment, smooth slow tilt-down following the light beam, 35mm live-action cinema.
```

#### Сцена 5.3 (`1:07–1:09.5`) — Стрелецкое: жители занимают места и смотрят на экран
- **Режим Kling:** `Image-to-Video` (Start Frame: `00_references/locations/ref_loc_av_center_hall.jpg`)
- **Промпт для Kling AI:**
```text
Warm cinematic live-action wide shot inside the cozy modern Russian village audiovisual hall. Happy everyday Russian villagers of all ages — families, children, grandparents, including familiar neighbors — settle eagerly into the dark blue cushioned auditorium seats, taking off scarves and looking up with bright curiosity and excitement as the huge projection screen at the front begins to glow with vibrant deep-space starlight. Warm wood-slat walls reflecting soft screen glow, gentle crane glide across the audience, ARRI Alexa 35mm look.
```

#### Сцена 5.4 (`1:09.5–1:13`) — Крупные планы лиц с отражениями космоса и звёздного неба
- **Режим Kling:** `Text-to-Video` или с референсом зала `ref_loc_av_center_hall.jpg` (3.5–5s клип с плавной сменой крупного плана)
- **Промпт для Kling AI:**
```text
Heartwarming cinematic live-action close-up portraits inside a dark cozy modern village cinema hall. A 6-year-old Russian child opens their mouth in pure wonder and awe, sparkling blue-and-gold reflections of glowing nebulae, galaxies, and a starry night sky dancing softly across their eyes and face; slow smooth camera pan reveals an elderly grandfather smiling warmly beside them and young parents exchanging a touched loving glance, all illuminated by colorful shifting cosmic and nature projections from the big screen off-camera. Emotional realistic skin textures, shallow depth of field, ARRI Alexa 35mm cinema masterpiece.
```

#### Сцена 5.5 (`1:13–1:17`) — Общий восторг зрителей перед большим экраном с космосом
- **Режим Kling:** `Image-to-Video / Reference` (`@Scene`: `ref_loc_av_center_hall.jpg`)
- **Промпт для Kling AI:**
```text
Uplifting cinematic live-action reverse-angle medium-wide shot inside the modern village audiovisual hall @Scene packed with happy Russian villagers watching the huge bright screen displaying stunning vivid footage of Earth from space, northern lights, and majestic winter nature. Children point excitedly at the glowing screen, neighbors smile and share reactions with each other in the magical colorful glow filling the cozy hall. Smooth cinematic lateral dolly move, authentic joy, 35mm film grain.
```

---

### Блок 6. На память! Финал (1:17–1:30)

#### Сцена 6.1 + 6.2 (`1:17–1:22`) — Камера отъезжает от счастливых зрителей → стоп-кадр Polaroid
- **Режим Kling:** `Image-to-Video / Reference` (`@Scene`: `ref_loc_av_center_hall.jpg` + можно добавить `@Policeman`, `@HostessGoat` и др. в зрительный зал!)
- **Промпт для Kling AI (5s clip — на последних 1.5 сек на монтаже делаем freeze-frame + белую рамку Polaroid + звук затвора!):**
```text
Warm emotional cinematic wide shot facing the full audience of joyful Russian village residents sitting together in the cozy modern audiovisual hall @Scene, bathed in soft golden-blue light from the projection screen. Everyone looks warmly forward smiling happily like posing for a cherished family memory. The camera performs a very slow, smooth, steady pullback dolly-out capturing the entire smiling community together in one heartwarming frame. Authentic natural faces, warm festive cinema glow, ARRI Alexa 35mm look.
```

#### Сцена 6.3 + 6.4 (`1:22–1:26.5`) — Печать моментальной фотографии → Дед Мороз кладёт снимок в карман и смотрит в камеру
- **Режим Kling:** `Multi-Elements` (`@Element1`: `elem_char_ded_moroz.jpg`, `@Scene`: `ref_char_ded_moroz_and_snegurochkas.jpg`)
- **Промпт для Kling AI (5s clip):**
```text
Heartwarming cinematic close-up to medium shot inside the cozy village House of Culture foyer @Scene. First, a white-bordered instant photograph smoothly slides out of a small modern portable photo printer; @Element1's hand (in the deep red silver-embroidered Ded Moroz sleeve with white fur cuff) gently picks up the warm instant photo. Camera tilts smoothly up to @Element1 (Ded Moroz): he looks fondly at the snapshot, tucks it carefully and tenderly into his chest coat pocket near his heart, and then slowly raises his twinkling kind eyes to look directly into the camera with a warm knowing smile. Warm golden bokeh New Year tree lights in background, 35mm film.
```

#### Сцена 6.5 (`1:26.5–1:28.5`) — Снятие грима: три заведующих сельскими клубами подмигивают
- **Режим Kling:** `Image-to-Video` (Start Frame: `00_references/chars/ref_char_ded_moroz_and_snegurochkas.jpg`)
- **Промпт для Kling AI (3–5s clip):**
```text
Charming lighthearted cinematic medium shot starting from this exact frame of Ded Moroz and the two Snegurochkas standing together in the renovated village House of Culture foyer. In unison with playful cheerful smiles, Ded Moroz reaches up and smoothly takes off his red fur hat and theatrical white beard, revealing a warm friendly real Russian man (the village club director), while both Snegurochkas remove their pearl kokoshnik, fur cap, and long braided wigs, revealing two real smiling Russian women (the club directors). Holding their costume hats and beard in their hands, all three real club directors laugh warmly and playfully wink directly at the camera. Natural authentic faces, seamless smooth motion, warm New Year bokeh background, ARRI Alexa 35mm Russian cinema.
```

#### Сцена 6.6 (`1:28.5–1:30`) — Финальная заставка
- **Готовый файл:** `06_finale_77_90/shot_06_06_title_card.jpg` (1920×1080)
- **Как оформить на монтаже:** плавное растворение (`Cross Dissolve` 0.4 сек) из подмигивающих заведующих в заставку + лёгкий `Scale 100% -> 104%` (Ken Burns) + финальная реплика диктора: *«Новогоднее чудо уже рядом! С Новым годом!»*.

---

## 6. Дикторский текст целиком (финальная версия на 90 сек)

1. *(0:00–0:03)* «В трёх сёлах жизнь шла своим чередом...»
2. *(0:12–0:15)* «Кто-то занимался хозяйством...»
3. *(0:15–0:18)* «Кто-то готовился к празднику...»
4. *(0:18–0:21)* «Но в этом году новогоднее чудо решило выйти за пределы привычного мешка с подарками.»
5. *(0:33–0:38 — на карте)* «И вот новогодняя весть разлетается по всему округу. Три села. Три новых центра. Одно большое событие!»
6. *(0:59–1:02)* «Оказывается, есть новости, ради которых можно отложить даже самые важные дела. Ну, почти все!»
7. *(1:09.5–1:13)* «Три села. Три новых пространства. И целый мир впечатлений, который теперь рядом.»
8. *(1:13–1:17)* «Здесь технологии помогают встречаться, удивляться и открывать новое вместе.»
9. *(1:28.5–1:30)* «Новогоднее чудо уже рядом! С Новым годом!»

---

## 7. Бонус: промпты для догенерации дополнительных экшн-кадров в Nano Banana

> ℹ️ В текущей сессии были сгенерированы **все 10 базовых референсов (персонажи + локации), реалистичная базовая карта округа, 5 VFX-фаз карты, клуб Алексеевки, 11 индивидуальных `@Elements`, 2 экрана MAX и финальная заставка (итого 31 ассет)**, после чего сработал 5-часовой лимит генерации модели Nano Banana (`429 RESOURCE_EXHAUSTED`).  
> Для Kling AI имеющихся `@Elements` и локаций **уже достаточно**, чтобы запускать генерацию всех 24 сцен прямо сейчас. Но если позже (после сброса квоты или в другом окне Nano Banana) захочется сделать отдельные промежуточные стоп-кадры-подложки для самых сложных экшн-сцен, просто прикрепите указанный референс и вставьте промпт:

1. **Клуб Дмитриевки (полный 16:9 кадр)** — прикрепить `00_references/kling_elements/elem_loc_club_dmitrievka.jpg`:
   `Full-frame 16:9 photorealistic winter blue-hour shot of this exact 1-story modern renovated Russian village House of Culture (beige ventilated facade, brick trim, pine garland over glass double doors), warm golden lights glowing brightly inside spilling onto the snowy steps, ARRI Alexa 35mm, no text.`
2. **Клуб Стрелецкого (полный 16:9 кадр)** — прикрепить `00_references/kling_elements/elem_loc_club_streletskoye.jpg`:
   `Full-frame 16:9 photorealistic winter blue-hour shot of this exact contemporary white-and-warm-wood Russian village club with dark metal pitched roof, warm golden light glowing through tall glass windows and entrance doors onto fresh snow, ARRI Alexa 35mm, no text.`
3. **Коза открывает засов** — прикрепить `elem_char_hostess_and_goat.jpg` + `ref_loc_village_yard.jpg`:
   `16:9 photorealistic Russian live-action comedy still in this exact snowy courtyard: homemaker woman turned away near the brick shed in background, while the clever fluffy white goat in foreground nudges open the metal sliding latch on the wooden gate with its nose, crisp winter daylight, ARRI Alexa 35mm.`
4. **Дед Мороз и проектор в мешке** — прикрепить `elem_char_ded_moroz.jpg` + `elem_char_snegurochka_1_kokoshnik.jpg` + `ref_loc_av_center_hall.jpg`:
   `16:9 photorealistic live-action Russian comedy still inside this renovated village audiovisual hall: Ded Moroz comically trying to stuff a modern black digital cinema projector into his red velvet gift sack while Snegurochka watches calmly ready to help, warm interior lighting, ARRI Alexa 35mm.`
5. **Заведующие без грима (финал 1:26.5)** — прикрепить `ref_char_ded_moroz_and_snegurochkas.jpg`:
   `16:9 photorealistic live-action still of the EXACT SAME THREE PEOPLE in the same renovated club foyer, still wearing their red and light-blue coats, now holding their red hat, fake white beard, kokoshnik, and wigs in their hands, revealing their real natural hair and smiling real faces as three village club directors winking playfully at the camera, ARRI Alexa 35mm.`
6. **Расширенный состав: Пожилые жители села (дедушка и бабушка — `elem_char_elderly_couple`)** — для сцен 1.1, 1.2, 4.7, 4.8, 5.4, 6.1:
   `16:9 photorealistic live-action Russian cinema character reference sheet on a snowy modern Belgorod-style village street: a warm kind 72-year-old Russian grandfather in a neat dark quilted winter jacket, knit scarf and dark fur winter hat standing beside a cheerful 68-year-old Russian grandmother in a burgundy modern winter coat and patterned wool shawl over her head, natural warm smiling weathered faces, ARRI Alexa 35mm, crisp winter daylight, no text.`
7. **Расширенный состав: Молодая семья с детьми + пожилая соседка (`elem_char_families_and_kids`)** — для сцен 1.2, 4.7, 4.8, 5.3, 5.4:
   `16:9 photorealistic live-action Russian cinema character reference sheet on a snowy modern village street: young parents (~34-36 in modern winter puffer jackets) with a 7-year-old boy and 5-year-old girl in colorful winter snowsuits, knit pom-pom hats and mittens, alongside a warm smiling 70-year-old neighbor woman in a dark winter coat and knitted beret, authentic everyday modern Russian people, ARRI Alexa 35mm, crisp winter daylight, no text.`
8. **Расширенный состав: Воспитательница и дети в костюмах снежинок и зайцев (`elem_char_kindergarten_cast`)** — прикрепить `ref_loc_kindergarten_hall.jpg`:
   `16:9 photorealistic live-action Russian cinema reference shot inside this exact kindergarten music hall: a kind smiling 35-year-old Russian female teacher in a neat festive dress surrounded by four adorable 4-5 year old preschoolers in white sparkly snowflake tulle dresses and cute plush white bunny costumes with tall soft ears, natural joyful expressions, ARRI Alexa 35mm, no text.`
