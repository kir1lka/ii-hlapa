# 🎬 Раскадровка Блока 3 — «Округ загорается!» (`0:33–0:39`)
**Папка:** `03_map_33_41/`  
**Общая длительность блока:** 6 секунд (2 основные сцены / 6 пиксельно-выровненных ключевых VFX-кадров строго по `Испр. посекундная раскадровка.docx`)  
**Визуальный лист раскадровки:** `STORYBOARD_SHEET_03_MAP.jpg`  
**Диктор (`0:36–0:39`):**  
> *«И новогодняя весть разлетается по всему округу!»*

---

## Сцена 3.1 (`0:33–0:36`, 3 с) — Карта Яковлевского округа и три золотистых огонька
**Действие:** На экране появляется зимняя ночная карта Яковлевского муниципального округа (вид сверху). По очереди загораются три золотистых огонька: **Дмитриевка → Алексеевка → Стрелецкое**.  
**Звук:** Три волшебных музыкальных акцента (под вспышку каждого села).

### Ключевые кадры Сцены 3.1 (пиксельно выровненные):
- **Кадр 3.1А (`0:33–0:34`):** `map_01_contour_base.jpg` — проступает золотистый контур Яковлевского муниципального округа *(при плавном появлении из темноты можно стартовать с `map_00_dark_unlit.jpg`)*.
- **Кадр 3.1Б (`0:34–0:34.7`):** `map_02_beacon1_dmitrievka.jpg` — загорается 1-й золотистый огонёк (**Дмитриевка**, слева).
- **Кадр 3.1В (`0:34.7–0:35.3`):** `map_03_beacon2_alekseyevka.jpg` — золотой свет бежит по дороге и зажигает 2-й огонёк (**Алексеевка**, сверху в центре).
- **Кадр 3.1Г (`0:35.3–0:36`):** `map_04_beacon3_all_pulsing.jpg` — загорается 3-й огонёк (**Стрелецкое**, справа); все три села сияют вместе.

**Промпт для будущего видео (Start = `map_01_contour_base.jpg`, End = `map_04_beacon3_all_pulsing.jpg`):**
```text
Steady locked-off cinematic aerial winter night map view matching 图片1. The warm golden glowing district border contour shimmers gently against the snowy blue-hour landscape. One by one, three warm golden village beacons ignite in sequence: first Dmitrievka on the left bursts with festive golden light, then a warm trail of light runs along the snowy road to ignite Alekseyevka at top center, and finally Streletskoye on the right ignites until all three villages glow brightly together as in 图片2. Three crisp magical musical chimes synchronized with the three light bursts, high-end feature film VFX, no text or HUD icons.
```

---

## Сцена 3.2 (`0:36–0:39`, 3 с) — Световые волны и единая светящаяся сеть
**Действие:** От трёх горящих точек расходятся золотые световые волны. Они соединяются в единую светящуюся сеть по всему округу.  
**Звук / Диктор:** *«И новогодняя весть разлетается по всему округу!»*

### Ключевые кадры Сцены 3.2 (сгенерированы Nano Banana поверх `map_04_beacon3_all_pulsing.jpg`):
- **Кадр 3.2А (`0:36–0:37.5`):** `map_04b_light_waves_36_37.jpg` — от трёх горящих сёл во все стороны по заснеженным полям и лесам расходятся мягкие концентрические золотые световые волны.
- **Кадр 3.2Б (`0:37.5–0:39`):** `map_04c_glowing_network_37_39.jpg` — волны и сияющие золотые линии дорог соединяют Дмитриевку, Алексеевку и Стрелецкое в единую светящуюся праздничную сеть по всему Яковлевскому округу.
- *(Дополнительный кадр для перехода в Блок 4, если понадобится зум-влет: `map_05_zoom_transition.jpg`.)*

**Промпт для будущего видео (Start = `map_04_beacon3_all_pulsing.jpg`, Mid = `map_04b_light_waves_36_37.jpg`, End = `map_04c_glowing_network_37_39.jpg`):**
```text
Steady majestic aerial winter night VFX shot starting from 图片1. From all three brightly glowing golden villages (Dmitrievka, Alekseyevka, Streletskoye), luminous concentric golden light waves ripple smoothly outward across the snow-covered fields and pine forests, reflecting warm gold off the snowdrifts. The expanding light waves overlap and weave together with glowing fairy-light roads into a single unified radiant golden network spanning the entire district all the way to the golden border contour as in 图片2. Uplifting festive orchestral swell, photorealistic Russian cinema VFX, no on-screen text.
```
