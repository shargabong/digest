# Дайджест новостей

Сайт с ежедневными новостями из RSS. Есть поиск, фильтр по тегам и отметка прочитанных.

- Сайт: https://shargabong.github.io/digest/
- Код: https://github.com/shargabong/digest

## Как устроено

n8n утром собирает новости из Хабр, 3DNews и iXBT. Модель в Ollama делает короткий пересказ и ставит теги. Google Apps Script складывает всё в таблицу, отсекает дубли и отдаёт фронту в JSON.

Фронт на React 19, TypeScript и Vite. Фильтры считаются прямо при рендере. Отметку прочитанного держит `localStorage`.

## Запуск

```sh
npm install
npm run dev
```

Проверки:

```sh
npm run build
npm run lint -- --deny-warnings
npm test
```
