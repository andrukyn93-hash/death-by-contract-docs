# ARCHITECTURE v0.1

Статус: предложение. Кода нет. Основа — `docs/GAME_DESIGN.md`.

---

## 1. Выбор технологии

**Решение: TypeScript + Vite; UI — Preact; сцена — PixiJS;
Windows — Tauri 2; Android/iOS — Capacitor.**

| Критерий | Web (TS) | Godot 4 | Unity |
|---|---|---|---|
| Вайб-кодинг с AI | **отлично**: один язык, hot reload, тесты | средне: GDScript/сцены в бинарях | слабо: тяжёлый редактор, лицензии |
| Интерфейс (много таблиц/цифр) | **DOM — лучший** | средний | средний |
| 2D-анимация | PixiJS — достаточно | **сильно** | сильно |
| Windows-сборка | Tauri ~5 МБ | **нативно** | нативно |
| Android | Capacitor | **нативно** | нативно |
| iOS | Capacitor (нужен macOS) | нужен macOS | нужен macOS |
| Тестирование логики | **vitest, без движка** | GUT, слабее | NUnit |
| Размер/скорость | ок для 2D | **лучше** | хуже |

Почему не Godot/Unity: вся логика — числа, таблицы и тексты; рендер простой
(спрайты + карточки). Web даёт мгновенную проверку в браузере, чистую
симуляцию без движка и нормальную упаковку на 3 платформы. iOS в любом
варианте требует macOS.

Риск: WebView на старых Android. Смягчение: целевая версия Android 10+,
тест на слабом устройстве.

---

## 2. Слои

```
┌──────────────────────────────────────────┐
│ platform: Tauri / Capacitor / браузер    │
├──────────────────────────────────────────┤
│ ui: Preact-экраны, PixiJS-сцена          │
├──────────────────────────────────────────┤
│ app: стор, команды, сохранения, локализация │
├──────────────────────────────────────────┤
│ core: симуляция, бой, экономика, прогресс │  ← без DOM, детерминизм
├──────────────────────────────────────────┤
│ data: JSON/TS-контент + схемы            │
└──────────────────────────────────────────┘
```

Правило: `core` не импортирует ничего из `ui`, `platform`, `pixi`.
Любое действие игрока — команда в `core`, UI только отображает состояние.

---

## 3. Структура

```
src/
  core/
    rng.ts            seeded RNG (mulberry32)
    stats.ts          статы, модификаторы, формулы
    combat.ts         ATB-бой, навыки, исходы
    journey.ts        генерация событий, прогресс, чекпоинты
    loot.ts           дроп, редкости, аффиксы, камни
    heroes.ts         уровни, специализации, травмы, узы
    guild.ts          здания, апгрейды, найм
    economy.ts        цены, магазин, репутация
    offline.ts        оффлайн-симуляция
    save.ts           сериализация + миграции
    types.ts
  data/
    races.ts  classes.ts  skills.ts  sets.ts  gems.ts
    items.ts  food.ts  injuries.ts  traits.ts  research.ts
    dungeons/forest.json ... 
    events/forest.json ...
    strings/ru.json  en.json
  app/
    store.ts          состояние + подписки
    commands.ts       действия игрока
    i18n.ts
    persistence.ts
  ui/
    screens/Guild.tsx  Barracks.tsx  Tavern.tsx ...
    components/...
    scene/PixiScene.ts
  main.tsx
scripts/
  gen-content.mjs     генерация текстов через AITunnel
  gen-art.mjs         генерация иллюстраций
  validate-content.mjs проверка JSON по схеме
  balance.mjs         1000 прогонов, отчёт
tests/
  core/*.test.ts
```

---

## 4. Симуляция

- Фиксированный тик 10 Гц; бой и события — очередь детерминированных шагов.
- Время забега не зависит от FPS: рендер проигрывает уже посчитанные события.
- RNG с сидом на забег (`seed = hash(saveSeed, tier, runId)`), чтобы
  отладка и тесты были воспроизводимы.
- Скорость x1/x2/x4 — множитель проигрывания анимации, не симуляции.
- Оффлайн: `steps = min(12h, elapsed) × 0.6 × rate`, прогон тех же функций.

### Формулы (v0.1)

```ts
hit    = clamp(ACC / (ACC + EVA), 0.55, 0.98)
crit   = clamp(CRIT, 0, 0.75)
dmg    = stat * mult * (100 / (100 + DEF)) * (crit ? 1.5 + critDmg : 1)
heal   = MAG * mult * (1 + healBonus)
xpNext = round(80 * level ** 1.35)
cost   = round(base * 1.6 ** (level - 1))
```

---

## 5. Данные

Контент — только данные, не код. Пример события:

```json
{
  "id": "forest_012",
  "type": "npc",
  "weight": 10,
  "tier": [1],
  "title": { "ru": "Заблудший торговец", "en": "Lost Merchant" },
  "text": { "ru": "...", "en": "..." },
  "art": "events/forest/merchant.png",
  "outcomes": [
    { "weight": 60, "effects": [{ "kind": "gold", "value": 40 }] },
    { "weight": 30, "effects": [{ "kind": "item", "rarity": 2 }] },
    { "weight": 10, "effects": [{ "kind": "trait", "id": "blessed" }] }
  ]
}
```

Схемы проверяются `validate-content.mjs` (zod) в CI и при сборке.
Все тексты — ключи в `strings/*.json`, никаких строк в коде.

---

## 6. Сохранение

```json
{
  "version": 1,
  "seed": 123456,
  "createdAt": "2026-12-11T00:00:00Z",
  "guild": { "level": 1, "gold": 0, "materials": {}, "renown": 0 },
  "buildings": { "barracks": 1, "workshop": 1 },
  "heroes": [],
  "items": [],
  "shop": { "reputation": 0, "shelves": [] },
  "journey": { "tier": 1, "event": 0, "checkpoint": 0 },
  "settings": { "lang": "ru", "speed": 2 }
}
```

- Автосейв: 30 с и после каждого события; пишется в IndexedDB (браузер)
  или в файл (Tauri/Capacitor), плюс ротация 3 бэкапов.
- Миграции: `migrate(save)` по версиям, старые сейвы не ломаются.

---

## 7. UI

- Экраны — Preact-компоненты, состояние из `app/store`.
- Гильдия — PixiJS: спрайты зданий, анимации, клики.
- Забег — PixiJS-сцена (фон, спрайты, эффекты) + DOM-оверлей (лог, кнопки).
- Стиль: CSS-переменные под палитру, 9-slice панели, крупные цифры.
- Локализация: `t(key)` + плюрализация; переключение без перезагрузки.

---

## 8. Контент-пайплайн (AITunnel)

Ключ: `D:\AI\newlife\api_aitunnel.txt`, только через `scripts/ai.ps1`
(см. `docs/AI_ACCESS.md`). Ключ не печатать и не коммитить.

1. `gen-content.mjs` — промпт по шаблону → JSON → zod-валидация → вычитка.
2. `gen-art.mjs` — арт по манифесту (`art-source/manifest.json`):
   промпт = английский текст события + стиль-суффикс → PNG-кэш
   `art-source/events/<id>.png` → WebP 1360×765 в `public/art/events/<id>.webp`.
3. Выбранная модель: `mai-image-2.7-flash` (~1.87 ₽/кадр, 16:9 через
   `aspect_ratio`). Тест пяти моделей — `public/art/compare.html`.
4. Стиль-гайд: «painted fantasy, dark mossy forest, dusk, warm lantern light,
   muted earthy palette, painterly brushwork, no text, no UI, 16:9».
5. UI: `EventArt` показывает `<id>.webp` с медленным панорамированием;
   если файла нет — процедурная SVG-сцена (fallback, не удалять).
6. Бюджет: партия 50 иллюстраций ≈ 95 ₽; лог и расход в `art-source/progress.log`.

---

## 9. Тесты и качество

| Уровень | Инструмент | Что проверяем |
|---|---|---|
| Unit | vitest | формулы, дроп, уровни, экономика |
| Balance | `balance.mjs` | 1000 забегов: время, смертность, золото/час |
| Content | zod | все JSON, ключи локализации, ссылки на арт |
| E2E | Playwright | найм → забег → продажа → апгрейд |
| Save | vitest | миграции, битые сейвы |

Definition of Done фичи: логика в `core` + тесты + UI + строка в GDD.

---

## 10. Сборка

| Платформа | Инструмент | Примечание |
|---|---|---|
| Windows | Tauri 2 | WebView2, установщик NSIS/MSI |
| Android | Capacitor | minSdk 29, подпись keystore |
| iOS | Capacitor | **нужен macOS + Xcode**, иначе облачный Mac |
| Браузер | `vite build` | для отладки |

Порядок: Windows → Android → iOS. iOS-сборка — единственный внешний блокер.

---

## 11. Производительность

- 60 FPS; симуляция не в кадре.
- Память < 300 МБ; атласы спрайтов, ленивая загрузка арта.
- Сейв < 1 МБ; старт < 3 с.
- Бой на 9 героев и 12 врагов — без просадок (спрайты, не физика).

---

## 12. Что решить до релиза

1. Площадки и цена (`docs/OPEN_QUESTIONS.md` §9): Steam + Google Play + App Store.
2. Упаковка Windows через Tauri 2 (нужен Rust), затем Android/iOS.
3. Финальный набор контента (события, враги, предметы, сеты) и арт/звук.
