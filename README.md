# Max Task WebAPP

## Описание проекта

Max Task WebAPP — это полнофункциональное веб-приложение для управления задачами и заметками, разработанное специально для интеграции с Max Bot. Приложение предоставляет удобный интерфейс для создания и управления задачами, заметками, тегами.

### Основные возможности

- ✅ **Управление задачами** — создание, редактирование, удаление задач с дедлайнами
- 📝 **Заметки** — создание и управление заметками с поддержкой поиска
- 🏷️ **Теги** — организация задач и заметок с помощью тегов
- 🔔 **Напоминания** — автоматические уведомления о приближающихся дедлайнах
- 🌐 **Русский интерфейс** — полностью локализованный интерфейс
- 🔐 **Авторизация** — автоматическая авторизация 

## Технологический стек

### Backend

- **Python** 3.11
- **FastAPI** 0.115.6 — современный веб-фреймворк для создания API
- **Uvicorn** 0.32.1 — ASGI сервер для запуска FastAPI
- **SQLAlchemy** 2.0.36 — ORM для работы с базой данных
- **Pydantic** 2.10.4 — валидация данных и настройки
- **python-jose** 3.3.0 — работа с JWT токенами для аутентификации
- **APScheduler** 3.10.4 — планировщик задач для уведомлений
- **requests** 2.32.3 — HTTP клиент для работы с внешними API

### Frontend

- **Node.js** 20
- **React** 18.3.1 — библиотека для создания пользовательских интерфейсов
- **Vite** 5.4.11 — быстрый сборщик и dev-сервер
- **TypeScript** 5.6.3 — типизированный JavaScript
- **React Router** 6.28.0 — маршрутизация в React приложении
- **TanStack Query** 5.62.11 — управление состоянием сервера и кэшированием

### База данных

- **SQLite** — легковесная файловая база данных

### Инфраструктура

- **Docker** — контейнеризация приложения
- **Docker Compose** 3.8 — оркестрация контейнеров
- **Nginx** — reverse proxy для продакшн окружения
- **Let's Encrypt** — автоматические SSL сертификаты

## Быстрый старт

### Вариант 1: Локальный запуск без Docker

**📖 Подробная инструкция:** [LOCAL_SETUP.md](LOCAL_SETUP.md)

Самый простой способ запустить проект на новом ПК. Инструкция включает:
- Установку всех зависимостей
- Настройку backend, webhook сервера и frontend
- Подписку на вебхуки
- Решение типичных проблем

**Краткая инструкция:**

#### Backend

**Windows (PowerShell):**
```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

**Mac/Linux:**
```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

#### Frontend
```bash
cd frontend
npm install
# Создайте файл .env.local с содержимым: VITE_API_URL=http://localhost:8000
npm run dev
```

После запуска:
- **Фронтенд**: http://localhost:5173
- **Бэкенд**: http://localhost:8000

### Вариант 2: Локальный запуск через Docker

**📖 Подробная инструкция:** [DOCKER_LOCAL.md](DOCKER_LOCAL.md)

Запуск всего приложения через Docker Compose. Подходит для быстрого старта без установки зависимостей на хост-систему.

### Вариант 3: Деплой на сервер

**📖 Подробная инструкция:** [DEPLOY.md](DEPLOY.md)

Полная инструкция по деплою на продакшн сервер с поддержкой двух вариантов:
- Деплой с автоматическим GitHub Pages
- Деплой без GitHub (ручной деплой фронтенда)

## Авторизация

Приложение поддерживает автоматическую авторизацию через URL параметры для тестирования:

```
http://localhost:5173/login?user_id={max_user_id}&first_name=Иван&last_name=Иванов&username=ivan_ivanov
```

**Параметры:**
- `user_id` (обязательный) - уникальный идентификатор пользователя
- `first_name` (опционально) - имя пользователя
- `last_name` (опционально) - фамилия пользователя
- `username` (опционально) - имя пользователя (username)

Приложение автоматически извлечёт данные из URL, выполнит авторизацию/регистрацию и перенаправит на главную страницу.

## Документация

- **[LOCAL_SETUP.md](LOCAL_SETUP.md)** — подробная инструкция по локальному запуску без Docker
- **[DOCKER_LOCAL.md](DOCKER_LOCAL.md)** — инструкция по локальному запуску через Docker
- **[DEPLOY.md](DEPLOY.md)** — полная инструкция по деплою на продакшн сервер

## Структура проекта

```
Max-Task-MVP/
├── backend/                    # Backend (FastAPI)
│   ├── app/                   # Код приложения
│   │   ├── core/              # Конфигурация
│   │   ├── models/            # Модели базы данных
│   │   ├── routers/           # API роутеры
│   │   ├── services/          # Бизнес-логика
│   │   ├── main.py            # Точка входа
│   │   ├── db.py              # Настройка БД
│   │   └── schemas.py         # Pydantic схемы
│   ├── data.sqlite3           # База данных (создаётся автоматически)
│   ├── requirements.txt       # Python зависимости
│   ├── webhook_server.py      # Webhook сервер
│   ├── subscribe_webhook.py   # Скрипт подписки на вебхуки
│   ├── Dockerfile             # Dockerfile для backend
│   └── Dockerfile.webhook     # Dockerfile для webhook сервера
├── frontend/                  # Frontend (React + Vite)
│   ├── src/                   # Исходный код
│   │   ├── api/               # API клиент
│   │   ├── auth/              # Авторизация
│   │   ├── ui/                # UI компоненты
│   │   │   ├── components/    # React компоненты
│   │   │   ├── contexts/      # React контексты
│   │   │   ├── locales/       # Локализация
│   │   │   └── pages/         # Страницы приложения
│   │   └── utils/             # Утилиты
│   ├── package.json           # Node.js зависимости
│   ├── vite.config.ts         # Конфигурация Vite
│   ├── Dockerfile             # Dockerfile для dev
│   ├── Dockerfile.build       # Dockerfile для сборки
│   └── Dockerfile.deploy      # Dockerfile для деплоя
├── docker-compose.yml         # Docker Compose для локальной разработки
├── docker-compose.github.yml  # Docker Compose для деплоя с GitHub Pages
├── docker-compose.manual.yml  # Docker Compose для ручного деплоя
├── deploy-github.sh           # Скрипт деплоя на GitHub Pages
├── deploy-manual.sh           # Скрипт ручного деплоя
├── env.example                # Пример файла переменных окружения
├── README.md                  # Этот файл
├── LOCAL_SETUP.md             # Инструкция локального запуска
├── DOCKER_LOCAL.md            # Инструкция локального запуска через Docker
└── DEPLOY.md                  # Инструкция деплоя на сервер
```

## Требования

### Для локального запуска без Docker:
- Python 3.11 или новее
- Node.js 18 или новее
- npm (устанавливается вместе с Node.js)

### Для локального запуска через Docker:
- Docker
- Docker Compose

### Для деплоя на сервер:
- VPS с публичным IP адресом
- Домен (или поддомены) для backend и webhook
- Docker и Docker Compose на сервере
- (Опционально) GitHub аккаунт для автоматического деплоя фронтенда

## Лицензия

Проект разработан для использования с Max Bot.
