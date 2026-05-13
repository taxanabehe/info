# Архитектура проекта University DPO

## Краткое описание

**University DPO** — веб-приложение для управления дополнительным профессиональным образованием. Студенты могут просматривать курсы, подавать заявки и задавать вопросы. Администраторы-организаторы управляют заявками, отвечают на вопросы и скачивают документы студентов.

### Стек

| Слой | Технологии |
|---|---|
| Фронтенд | Vue 3, Vite, Vue Router |
| Бэкенд | Go, Gin, PostgreSQL, sqlx |
| Авторизация | JWT (HS256, 24 часа) |
| Почта | SMTP (Gmail) через gomail |
| Сервер | VPS Linux, nginx (reverse proxy), systemd |

---

## Фронтенд — обзор

SPA на Vue 3. Все страницы рендерятся на клиенте. Взаимодействует с бэкендом через REST API по базовому URL из переменной окружения `VITE_API_URL`.

**Роли пользователей:**
- `student` — видит личный кабинет с зачисленными курсами
- `organizer` — видит панель администратора

**Главные страницы:**
- `/courses` — каталог курсов с фильтрами
- `/courses/:slug` — карточка курса, форма заявки, форма вопроса
- `/login` — вход
- `/account` — личный кабинет студента
- `/admin/*` — панель администратора (заявки, вопросы, документы)

---

## Бэкенд — обзор

REST API на Go (Gin). Слушает порт `8080`. Хранит данные в PostgreSQL. Генерирует JWT при логине. Отправляет email при изменении статуса заявки и ответе на вопрос.

**Открытые маршруты** (без авторизации):
- `GET /api/streams` — список курсов (с фильтрами)
- `GET /api/streams/:slug` — один курс
- `GET /api/categories`, `/api/formats`, `/api/program-types` — справочники
- `POST /api/applications` — подать заявку
- `POST /api/questions` — задать вопрос
- `POST /api/auth/login` — вход

**Защищённые маршруты** (требуют `Authorization: Bearer <token>`):
- `GET /api/account/courses` — курсы студента
- `POST /api/account/documents` — загрузить документы
- `GET /api/admin/applications` — все заявки
- `GET /api/admin/questions` — все вопросы
- `GET /api/admin/documents` — список документов
- `GET /api/admin/documents/file` — скачать документ
- `POST /api/admin/questions/:id/answer` — ответить на вопрос
- `POST /api/admin/applications/:id/status` — обновить статус заявки

---

---

# Подробное описание

## Фронтенд

### Структура

```
frontend/src/
├── api.js            # Все обращения к бэкенду
├── router.js         # Маршруты и навигационные гарды
├── main.js           # Точка входа
├── App.vue           # Корневой компонент
├── components/
│   ├── TheHeader.vue
│   ├── TheFooter.vue
│   ├── Breadcrumbs.vue
│   ├── AdminSidebar.vue
│   └── Toast.vue
└── views/
    ├── MainContent.vue       # Каталог курсов
    ├── CourseDetail.vue      # Страница курса
    ├── Login.vue             # Логин
    ├── AccountPanel.vue      # Личный кабинет
    ├── AdminPanel.vue        # Обёртка админки
    ├── AdminApplications.vue
    ├── AdminQuestions.vue
    └── AdminDocuments.vue
```

### Авторизация и роли

После логина бэкенд возвращает JWT токен и метаданные (`role`, `organizer_id`). Всё это сохраняется в `localStorage`. Навигационные гарды в `router.js` парсят токен прямо на клиенте — проверяют поле `exp`, чтобы убедиться, что токен не истёк.

```
localStorage → token (JWT)
           → role ("student" | "organizer")
           → organizer_id
```

Гарды работают так:
- `/account` — только для студентов, организатор редиректится в `/admin`
- `/admin/*` — только для организаторов, остальных редиректит на `/`
- `/login` — если уже залогинен, редирект в зависимости от роли

### API-клиент

`api.js` — тонкая обёртка над `fetch`. Берёт `VITE_API_URL` из переменных окружения. В защищённых запросах достаёт токен из `localStorage` и добавляет заголовок `Authorization`.

### Сборка

```bash
npm run build   # Создаёт dist/
```

`dist/` отдаётся nginx как статика.

---

## Бэкенд

### Структура

```
backend/
├── cmd/
│   ├── main.go          # Старт сервера, роутер, CORS
│   └── hash/main.go     # Утилита для генерации bcrypt-хешей
├── internal/
│   ├── db/              # Подключение к PostgreSQL
│   ├── handler/         # HTTP-обработчики
│   ├── middleware/       # AuthRequired (JWT)
│   ├── model/           # Структуры данных
│   ├── repository/      # Запросы к БД
│   └── email/           # Отправка писем
├── static/              # Статичные файлы (образцы документов)
├── uploads/             # Загружённые документы студентов
└── .env                 # Переменные окружения (не в git)
```

### База данных

PostgreSQL. Соединение через `sqlx`. Основные таблицы:

| Таблица | Назначение |
|---|---|
| `accounts` | Аккаунты (email, password_hash, role) |
| `users` | Профиль студента (ФИО, телефон) |
| `organizers` | Профиль организатора |
| `courses` | Курсы (название, описание, категория) |
| `course_streams` | Потоки курса (даты, цена, слоты, slug) |
| `applications` | Заявки студентов |
| `application_status` | Статусы заявок (pending, approved, rejected) |
| `questions` | Вопросы к курсам |

### Авторизация (JWT)

- Алгоритм: HS256
- Время жизни: 24 часа
- Секрет: `JWT_SECRET` из `.env`
- Middleware `AuthRequired()` проверяет заголовок `Authorization: Bearer <token>` и кладёт в контекст Gin: `account_id`, `role`, `organizer_id`

### Загрузка документов

Студент отправляет файлы через `POST /api/account/documents`. Файлы сохраняются в `uploads/<email>/`. Разрешённые расширения: `.jpg`, `.png`, `.gif`, `.webp`, `.pdf`, `.doc`, `.docx`. Лимит — 10 МБ на файл, 30 МБ на весь запрос.

Администратор скачивает документы через `GET /api/admin/documents/file?path=...`.

### Логика заявок

1. Студент подаёт заявку: создаётся или обновляется запись `users` (upsert по email), создаётся `application`.
2. Дублирующие заявки со статусом `pending` или `approved` блокируются на уровне БД.
3. Если у студента ещё нет аккаунта — генерируется случайный пароль и создаётся `account`.
4. При смене статуса (approve/reject) уходит письмо на email. Если аккаунт только что создан — в письмо вкладывается сгенерированный пароль.

### Email

Используется `gomail` + Gmail SMTP (порт 465, SSL). Письма отправляются в горутинах (асинхронно), так что HTTP-ответ не ждёт SMTP.

---

## Сервер

### Инфраструктура

Проект развёрнут на VPS с публичным IP `109.205.58.33`. На сервере:

- **nginx** — принимает входящий трафик (80 порт), отдаёт фронтенд как статику и проксирует `/api/` на бэкенд
- **Go-бинарь** — запущен напрямую или через systemd, слушает `localhost:8080`
- **PostgreSQL** — работает локально на сервере

### Типовая конфигурация nginx

```nginx
server {
    listen 80;
    server_name 109.205.58.33;

    # Фронтенд: отдаём собранный dist/
    root /var/www/university-dpo/frontend/dist;
    index index.html;

    # SPA: все неизвестные пути → index.html (Vue Router обрабатывает сам)
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API: проксируем на Go-бэкенд
    location /api/ {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # Статика бэкенда (образцы документов)
    location /static/ {
        proxy_pass http://localhost:8080;
    }
}
```

---

## Проблемы с сервером и их решения

### 1. Захардкоженные URL в CORS

**Проблема:** В `main.go` список разрешённых источников для CORS прописан прямо в коде:

```go
AllowOrigins: []string{"http://localhost:5173", "http://109.205.58.33"},
```

Из-за этого при любом изменении адреса сервера (другой IP, появление домена, переход на HTTPS) нужно пересобирать бинарь. Аналогично была проблема с URL на фронтенде — коммит `Убраны захардкоженные url` это исправлял для клиентской части.

**Решение:** Читать разрешённые origins из переменной окружения:

```go
allowOrigins := strings.Split(os.Getenv("CORS_ALLOW_ORIGINS"), ",")
```

---

### 2. HTTP вместо HTTPS

**Проблема:** Сервис работает на чистом HTTP. Это означает, что JWT-токены и пароли передаются в открытом виде. CORS-конфиг тоже прописан с `http://`, а не `https://`.

**Решение:** Получить SSL-сертификат (Let's Encrypt через certbot + nginx), перевести всё на HTTPS, обновить `CORS_ALLOW_ORIGINS` и `VITE_API_URL`.

---

### 3. Бинарь в репозитории

**Проблема:** Скомпилированный файл `server` (Go-бинарь под Linux) закоммичен прямо в репозиторий. Это разбухает историю git и создаёт риск запуска устаревшего бинаря на сервере.

**Решение:** Добавить `server` в `.gitignore` и собирать бинарь на сервере через `make backend` или в CI/CD.

---

### 4. Нет автозапуска бэкенда

**Проблема:** Если сервер перезагрузится или бэкенд упадёт — приложение не поднимется само.

**Решение:** Создать systemd-юнит:

```ini
[Unit]
Description=University DPO Backend
After=network.target postgresql.service

[Service]
WorkingDirectory=/var/www/university-dpo/backend
ExecStart=/var/www/university-dpo/backend/server
EnvironmentFile=/var/www/university-dpo/backend/.env
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
systemctl enable university-dpo
systemctl start university-dpo
```

---

### 5. CORS не пропускает запросы с фронтенда

**Проблема:** Браузер блокировал запросы к API, потому что либо origin не совпадал с одним из двух захардкоженных значений, либо nginx передавал неверный Host-заголовок.

**Частая причина с nginx:** если nginx проксирует запрос и не передаёт правильный заголовок `Origin`, или если фронтенд обращается к серверу по адресу, которого нет в `AllowOrigins`.

**Решение:** Убедиться, что `AllowOrigins` содержит точный адрес, с которого открывается фронтенд в браузере пользователя (включая протокол и порт).

---

### 6. SPA-роутинг ломается при прямом переходе по URL

**Проблема:** Vue Router управляет маршрутами на клиенте. Если пользователь открывает `http://109.205.58.33/courses/some-slug` напрямую (или обновляет страницу), nginx пытается найти файл по этому пути на диске — не находит — и отдаёт 404.

**Решение:** Директива `try_files $uri $uri/ /index.html;` в конфиге nginx — она фоллбэчит на `index.html`, и Vue Router сам разбирается с маршрутом.

---

### 7. Файлы загрузок недоступны напрямую

**Проблема:** Папка `uploads/` содержит документы студентов, но она не отдаётся через nginx напрямую. Доступ к файлам — только через защищённый эндпоинт `GET /api/admin/documents/file`, что правильно с точки зрения безопасности. Однако если nginx настроен отдавать `uploads/` как статику — документы становятся публично доступны без авторизации.

**Решение:** Убедиться, что в nginx нет `location /uploads/` с `alias` или `root`. Доступ только через бэкенд.
