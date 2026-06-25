# CJM Capture Assistant — Landing Page

Лендинг для Chrome-расширения, которое помогает PO, консультантам и продуктовым командам фиксировать шаги и заметки пользователя прямо в браузере и превращать их в черновик CJM с помощью AI.

---

## Tech Stack

| Слой | Технология |
|---|---|
| Framework | React 18 + TypeScript |
| Bundler | Vite 5 |
| Styling | Tailwind CSS 3 + CSS-переменные (HSL-токены) |
| UI Components | shadcn/ui (Radix UI primitives) |
| Animations | Framer Motion |
| Forms | React Hook Form + Zod |
| Routing | React Router DOM v6 |
| Tests (unit) | Vitest + Testing Library |
| Tests (e2e) | Playwright |
| Deploy | Netlify (Node 20) |
| Fonts | Inter (body) + Plus Jakarta Sans (display) |

---

## Project Structure

```
vibe-coding-cjm-product/              ← корень репозитория
├── CLAUDE.md
├── README.md
├── netlify.toml                      ← конфиг деплоя Netlify
└── Vibe Coding/
    └── lovable-project-<uuid>/       ← основной проект (собирается здесь)
        ├── src/
        │   ├── pages/
        │   │   ├── Index.tsx         ← единственная страница-лендинг
        │   │   └── NotFound.tsx      ← 404
        │   ├── components/
        │   │   ├── landing/          ← секции лендинга (по одной на файл)
        │   │   │   ├── SiteHeader.tsx
        │   │   │   ├── HeroSection.tsx
        │   │   │   ├── SegmentsSection.tsx
        │   │   │   ├── HowItWorksSection.tsx
        │   │   │   ├── FeaturesSection.tsx
        │   │   │   ├── UseCasesSection.tsx
        │   │   │   ├── RoadmapSection.tsx
        │   │   │   ├── WaitlistSection.tsx
        │   │   │   └── SiteFooter.tsx
        │   │   ├── ui/               ← shadcn/ui компоненты (не трогать вручную)
        │   │   └── NavLink.tsx
        │   ├── hooks/                ← кастомные хуки (use-mobile, use-toast)
        │   ├── lib/utils.ts          ← утилиты (cn для classNames)
        │   ├── index.css             ← CSS-токены и базовые стили
        │   └── App.tsx               ← роутер
        ├── public/                   ← статика (favicon, robots.txt)
        ├── src/test/                 ← unit-тесты
        ├── vite.config.ts
        ├── tailwind.config.ts
        ├── playwright.config.ts
        └── package.json
```

**Важно:** build-директория (`dist/`) и `node_modules/` в git не входят (`.gitignore`). Netlify собирает проект командой `npm install && npm run build` из папки `Vibe Coding/lovable-project-<uuid>/`.

---

## Conventions

**Коммиты** — Conventional Commits:
```
feat: добавить секцию с отзывами
fix: исправить валидацию email в WaitlistSection
chore: обновить зависимости
```

**Именование файлов:**
- Компоненты: `PascalCase.tsx` (например, `HeroSection.tsx`)
- Хуки: `use-kebab-case.ts` (например, `use-mobile.tsx`)
- Утилиты: `kebab-case.ts`

**Именование веток:**
- `feat/<описание>` — новая функциональность
- `fix/<описание>` — исправление бага
- `claude/<описание>` — ветки, создаваемые Claude Code

**Компоненты:** каждая секция лендинга — отдельный файл в `src/components/landing/`. Не мешать логику разных секций в одном файле.

---

## Environment

Переменных окружения в коде на данный момент нет. Когда появится реальный API для waitlist, понадобятся:

```
VITE_WAITLIST_API_URL=    # endpoint для отправки формы waitlist
VITE_WAITLIST_API_KEY=    # [заполни сам] ключ доступа к API (если требуется)
```

> Все переменные для Vite должны начинаться с `VITE_`, иначе они недоступны в браузере. Секреты хранить только в Netlify UI → Environment Variables, никогда не коммитить.

---

## What Claude Should Know

1. **Это лендинг-MVP, не само расширение.** Расширение для Chrome ещё не разработано — лендинг собирает waitlist и описывает продукт.

2. **Waitlist-форма — заглушка.** `WaitlistSection.tsx` симулирует отправку через `setTimeout`. Реальный API endpoint нужно подключить (поле `onSubmit`).

3. **Путь с пробелом в имени папки.** Папка называется `Vibe Coding` (с пробелом) — это важно для Netlify и любых shell-команд: оборачивать путь в кавычки.

4. **shadcn/ui компоненты** в `src/components/ui/` генерируются CLI shadcn. Редактировать их вручную можно, но осторожно — при регенерации изменения перезапишутся.

5. **Дизайн-система через CSS-переменные.** Все цвета — HSL-токены в `src/index.css`. Не использовать хардкод цветов напрямую в Tailwind — только через токены (`bg-primary`, `text-foreground`, `bg-accent` и т.д.).

6. **Анимации через Framer Motion.** `useInView` + `motion.div` — паттерн для анимации при скролле. Все секции ниже Hero используют этот паттерн.

7. **Аудитория продукта:** Product Owner'ы, продуктовые консультанты, UX-исследователи. Текст на русском языке. Не менять язык интерфейса.

8. **[заполни сам] Метрики и аналитика:** если подключена аналитика (GA, Mixpanel и т.д.) — опиши здесь, какие события трекаются и где.

9. **Пакетный менеджер и рабочая директория:** все `npm`/`bun`-команды выполнять из `"Vibe Coding/lovable-project-<uuid>/"`. В корне репозитория нет `package.json` — npm-команды из корня провалятся с ошибкой.

10. **Анимационный паттерн обязателен для новых секций:** при создании landing-секции всегда использовать `useInView(ref, { once: true, margin: "-80px" })` + `motion.div` с `animate={inView ? { opacity: 1, y: 0 } : {}}`. Секция `HeroSection` — единственное исключение (анимирует при загрузке страницы, не при скролле).

11. **Waitlist-форма — заглушка, требует замены перед продакшеном:** в `WaitlistSection.tsx` строка `await new Promise(resolve => setTimeout(resolve, 900))` имитирует API. Перед релизом заменить на реальный `fetch` к `VITE_WAITLIST_API_URL` и убрать `console.info("Waitlist signup:", data)`.

---

## Don't

1. **Не редактируй `src/components/ui/` напрямую для бизнес-логики** — эти файлы принадлежат shadcn/ui. Создавай обёртки в `src/components/`.

2. **Не добавляй хардкод цвета** (например, `text-[#5B4FCF]`) — используй только Tailwind-классы из дизайн-системы (`text-primary`, `text-accent` и т.д.).

3. **Не коммить `node_modules/`, `dist/` и `.env`-файлы** — они в `.gitignore`. Проверяй `git status` перед коммитом.

4. **Не менять базовый путь в `netlify.toml`** — build-путь настроен в UI Netlify, не дублируй `base =` в toml без необходимости (это ломало деплой ранее).

5. **Не отправлять реальные данные пользователей в `console.log`** — текущая заглушка в `WaitlistSection.onSubmit` логирует форму в консоль; убрать до продакшена.

6. **Не добавлять JSX напрямую в `Index.tsx`** — этот файл только импортирует секции. Любой новый блок контента — это новый файл в `src/components/landing/`, иначе ломается паттерн "одна секция = один файл".

7. **Не переопределять шрифты через `font-['Название']`** — использовать только `font-display` и `font-body` из `tailwind.config.ts`. При смене шрифта достаточно изменить одну переменную в `index.css`.

8. **Не добавлять новые роуты в React Router без `[[redirects]]` в `netlify.toml`** — Netlify отдаёт SPA как статику, прямое обращение к `/новый-роут` вернёт 404 от сервера, а не от React. Текущий wildcard `/*` → `/index.html` покрывает все роуты, пока они остаются в рамках SPA.

9. **Не запускать npm-команды из корня репозитория** — `package.json` находится в `Vibe Coding/lovable-project-<uuid>/`. Все команды (`npm install`, `npm run dev`, `npm run build`) выполнять только из этой папки.

10. **Не добавлять анимации без `useInView` на секции ниже Hero** — анимации без `useInView` срабатывают при монтировании, а не при скролле. Пользователь не увидит эффект, так как секция будет вне экрана в момент анимации.
