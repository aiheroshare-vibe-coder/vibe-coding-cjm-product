# vibe-coding-cjm-product
Vadik's vibe coding challenge

---

## О проекте

**CJM Capture Assistant** — лендинг для Chrome-расширения, которое помогает Product Owner'ам, консультантам и продуктовым командам фиксировать шаги и заметки пользователя прямо в браузере и превращать их в черновик Customer Journey Map с помощью AI.

### Что делает продукт

- **Быстрый capture в popup** — сохраняй наблюдение, не переключаясь между вкладками
- **Сессии исследования** — группируй заметки по задачам, гипотезам или конкурентам
- **Экспорт в JSON / Markdown** — готовь данные для презентаций и других инструментов
- **AI-черновик CJM** — на основе заметок ассистент предлагает структурированный черновик

> Лендинг собирает waitlist и описывает продукт. Само расширение для Chrome находится в разработке.

### Стек

| Слой | Технология |
|---|---|
| Framework | React 18 + TypeScript |
| Bundler | Vite 5 |
| Styling | Tailwind CSS 3 + shadcn/ui |
| Animations | Framer Motion |
| Forms | React Hook Form + Zod |
| Deploy | Netlify (Node 20) |

### Запуск локально

```bash
cd "Vibe Coding/lovable-project-891ecaff-45ad-4e00-980d-b9de14ca8cd0-2026-03-10"
npm install
npm run dev
```

### Деплой

Проект деплоится автоматически через Netlify при пуше в `main`. Конфигурация — в `netlify.toml`.
