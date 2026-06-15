# Dimi Search

Анимированный маскот-поисковик для сайтов на Astro. Рисуется чистым CSS — без растровых спрайтов, без `background-size` и без артефактов ресемплинга.

## Почему не спрайт

Этот маскот отличается от растровых десктопных петов. Все части головы, шлема, глаз, рук и ног нарисованы CSS-фигурами. Поэтому он чётко выглядит на retina-экранах, не дробит физические пиксели и не нуждается в `image-rendering`.

## Возможности

- CSS-маскот с анимациями: `run`, `bike`, `swim`, `search`, `happy`, `idle`.
- Плавающая кнопка в правом нижнем углу (можно оставить только маскота без фона и обводки).
- Панель поиска с областями «По разделу» / «Весь сайт».
- Горячие клавиши: `Esc` для закрытия, `Cmd/Ctrl + K` для открытия.
- Адаптивная вёрстка и `prefers-reduced-motion`.

## Установка

```bash
npm install dimi-search
```

## Использование в Astro

```astro
---
import DimiSearch from 'dimi-search/DimiSearch.astro';
---

<DimiSearch />
```

## API endpoint

Компонент ожидает endpoint `/api/dimi-search.json?q={query}&scope={scope}`, который возвращает:

```json
{
  "items": [
    {
      "type": "post" | "event",
      "title": "string",
      "description": "string",
      "categoryLabel": "string",
      "date": "2026-06-15",
      "url": "/posts/example/"
    }
  ]
}
```

Пример реализации на EmDash / Astro лежит в файле `dimi-search.json.ts.example`.

## Кастомизация

Все цвета и типографика завязаны на CSS-переменные с фолбеками:

- `--font-sans` — шрифт.
- `--color-accent` — акцентный цвет.
- `--color-bg`, `--color-bg-subtle` — фон.
- `--color-text`, `--color-text-secondary`, `--color-muted` — тексты.
- `--color-border`, `--color-border-subtle` — границы.

## Лицензия

MIT
