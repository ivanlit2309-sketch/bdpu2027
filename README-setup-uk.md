# Ялинка БДПУ — Firebase Realtime Database + GitHub Pages

## Важливо
Цей комплект використовує **Firebase Realtime Database**, а не Cloud Firestore. Файл правил `database.rules.json` має формат JSON і призначений для вкладки **Rules** саме Realtime Database.

## Конфігурація
`index.html` уже містить налаштування Web App і точний `databaseURL`:

`https://bdpu2026-27-default-rtdb.europe-west1.firebasedatabase.app`

Перед публікацією нічого додатково вставляти в конфігурацію не потрібно.

## Публікація правил
1. Відкрий Realtime Database → **Rules**.
2. Повністю заміни вміст редактора на вміст `database.rules.json`.
3. Натисни **Publish**.

## Публікація сайту на GitHub Pages
Завантаж у корінь репозиторію `index.html` та `.nojekyll`. `database.rules.json` зручно зберігати в репозиторії як резервну копію правил. У GitHub Pages обери `main` і `/(root)`.

## Модель доступу
Усі відвідувачі мають публічне читання та запис у трьох вузлах: `ornaments`, `letters`, `star`. Firebase Authentication не потрібна. Інші вузли закриті за замовчуванням. Це дозволяє кожному додавати та видаляти записи; будь-хто, хто знає URL бази, також може змінювати або видаляти ці дані напряму. Не зберігай у цих вузлах приватні дані.

## Структура даних
- `/ornaments/{pushKey}` — `toy`, `x`, `y`, `text`, `name`, `ts`
- `/letters/{pushKey}` — `text`, `ts`
- `/star/{pushKey}` — `type`, `value`, optional `label`, `ts`

Онлайн-оновлення працює через `onValue`, а нові елементи додаються через `push` + `set` та видаляються через `remove`.
