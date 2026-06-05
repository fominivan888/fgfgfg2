# 🏃 Marathon Pro — Веб-приложение

Полноценное веб-приложение для управления марафоном с авторизацией через Google и PostgreSQL базой данных.

**Стек:** Next.js 14 · TypeScript · Tailwind CSS · Prisma · NextAuth.js · PostgreSQL (Supabase)

---

## ⚡ Быстрый старт (5 шагов)

### Шаг 1 — База данных (Supabase, бесплатно)

1. Зайди на [supabase.com](https://supabase.com) → **New project**
2. Создай проект, запомни пароль
3. Перейди: **Settings → Database → Connection string → URI**
4. Скопируй строку вида:
   ```
   postgresql://postgres:[YOUR-PASSWORD]@db.xxxx.supabase.co:5432/postgres
   ```

---

### Шаг 2 — Google OAuth

1. Зайди на [console.cloud.google.com](https://console.cloud.google.com)
2. Создай проект → **APIs & Services → Credentials → Create Credentials → OAuth 2.0 Client ID**
3. Application type: **Web application**
4. Authorized redirect URIs добавь:
   - `http://localhost:3000/api/auth/callback/google` (для локальной разработки)
   - `https://твой-сайт.vercel.app/api/auth/callback/google` (для Vercel)
5. Скопируй **Client ID** и **Client Secret**

---

### Шаг 3 — Настройка переменных окружения

Скопируй `.env.example` в `.env.local`:

```bash
cp .env.example .env.local
```

Заполни `.env.local`:

```env
DATABASE_URL="postgresql://postgres:ПАРОЛЬ@db.XXXX.supabase.co:5432/postgres"
NEXTAUTH_SECRET="случайная-строка-32-символа"   # openssl rand -base64 32
NEXTAUTH_URL="http://localhost:3000"
GOOGLE_CLIENT_ID="xxxx.apps.googleusercontent.com"
GOOGLE_CLIENT_SECRET="GOCSPX-xxxx"
```

---

### Шаг 4 — Локальный запуск

```bash
# Установить зависимости
npm install

# Создать таблицы в базе данных
npx prisma generate
npx prisma db push

# Запустить
npm run dev
```

Открой [http://localhost:3000](http://localhost:3000) — увидишь страницу входа!

---

### Шаг 5 — Деплой на Vercel (бесплатно)

#### Вариант A: через GitHub (рекомендуется)

1. Загрузи проект на GitHub:
   ```bash
   git init
   git add .
   git commit -m "Marathon Pro initial"
   git remote add origin https://github.com/ТВО_ИМЯУSEРA/marathon-pro.git
   git push -u origin main
   ```

2. Зайди на [vercel.com](https://vercel.com) → **Import Git Repository**
3. Выбери репозиторий
4. В разделе **Environment Variables** добавь все переменные из `.env.local` (кроме `NEXTAUTH_URL`)
5. Добавь отдельно:
   ```
   NEXTAUTH_URL = https://твой-проект.vercel.app
   ```
6. Нажми **Deploy** ✅

#### Вариант B: через Vercel CLI

```bash
npm i -g vercel
vercel --prod
```

---

## 📁 Структура проекта

```
marathon-web/
├── app/
│   ├── api/
│   │   ├── auth/[...nextauth]/route.ts   # Google OAuth endpoint
│   │   ├── runners/route.ts              # GET все, POST новый
│   │   ├── runners/[id]/route.ts         # PATCH финиш, DELETE
│   │   └── marathon/route.ts             # GET/PUT настройки марафона
│   ├── dashboard/page.tsx                # Главный дашборд (всё приложение)
│   ├── login/page.tsx                    # Страница входа
│   ├── layout.tsx                        # Root layout
│   ├── providers.tsx                     # Session provider
│   └── globals.css                       # Стили
├── lib/
│   ├── prisma.ts                         # Prisma client singleton
│   └── auth.ts                           # NextAuth конфигурация
├── prisma/
│   └── schema.prisma                     # Схема базы данных
├── .env.example                          # Шаблон переменных
├── vercel.json                           # Конфигурация деплоя
└── README.md
```

---

## 🗄️ Схема базы данных

| Таблица | Описание |
|---------|----------|
| `User` | Пользователи (данные из Google) |
| `Account` | OAuth аккаунты (NextAuth) |
| `Session` | Сессии пользователей |
| `Runner` | Участники марафона |
| `Marathon` | Настройки марафона (1 на пользователя) |

Каждый пользователь видит **только своих** участников — данные изолированы.

---

## ✨ Функциональность

| Функция | Статус |
|---------|--------|
| Авторизация через Google | ✅ |
| Регистрация участников | ✅ |
| Поиск по ФИО, городу, дистанции | ✅ |
| Таймер старта / паузы / сброса | ✅ |
| Отметка финиша с фиксацией времени | ✅ |
| Удаление участников | ✅ |
| Таблица результатов с местами 🥇🥈🥉 | ✅ |
| Настройки марафона | ✅ |
| Адаптивный дизайн (мобильный) | ✅ |
| Данные хранятся в PostgreSQL | ✅ |
| Деплой на Vercel | ✅ |

---

## 🔒 Безопасность

- Все API-маршруты проверяют сессию через `getServerSession`
- Участники привязаны к `userId` — пользователь не может получить чужие данные
- Переменные окружения никогда не попадают в клиентский код

---

## 🆘 Частые проблемы

**`PrismaClientInitializationError`** — неверный `DATABASE_URL`. Проверь пароль и хост в Supabase.

**`OAuthCallback` ошибка** — добавь redirect URI в Google Console (точно как указано, со слэшем или без).

**Vercel: `prisma generate` не работает** — в `vercel.json` уже настроен `buildCommand`, пересобери деплой.
