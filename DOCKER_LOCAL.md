# Локальный запуск через Docker

Пошаговая инструкция по запуску проекта на вашем компьютере через Docker и Docker Compose. Этот способ удобен, если вы не хотите устанавливать Python и Node.js на вашу систему, или хотите быстро запустить проект без настройки окружения.

## Что такое Docker?

Docker — это платформа для контейнеризации приложений. Контейнеры позволяют упаковать приложение со всеми его зависимостями в изолированную среду, которая будет работать одинаково на любой системе.

**Преимущества использования Docker для локальной разработки:**
- ✅ Не нужно устанавливать Python и Node.js на хост-систему
- ✅ Все зависимости изолированы в контейнерах
- ✅ Быстрый запуск проекта
- ✅ Одинаковое окружение на всех машинах
- ✅ Легко удалить и пересоздать окружение

## Требования

Перед началом убедитесь, что у вас установлены:

1. **Docker**
   - Проверка: `docker --version`
   - Скачать: https://www.docker.com/get-started
   - **Важно:** Установите Docker Desktop (включает Docker и Docker Compose)

2. **Docker Compose**
   - Проверка: `docker compose version`
   - Обычно устанавливается вместе с Docker Desktop
   - Если не установлен: https://docs.docker.com/compose/install/

## Быстрый старт

### Шаг 1: Клонирование репозитория

```bash
# Клонируйте репозиторий (если еще не клонировали)
git clone https://github.com/TaCeiN/MAX-TASK
cd MAX-TASK
```

### Шаг 2: Создание файла .env (опционально)

Для локальной разработки можно использовать значения по умолчанию, но рекомендуется создать файл `.env`:

```bash
# Скопируйте пример
cp env.example .env
```

Откройте `.env` и настройте для локальной разработки:

```env
# Для локальной разработки можно использовать минимальные настройки
MAX_BOT_TOKEN=your_bot_token_here  # Опционально, если не используете webhooks
DATABASE_URL=sqlite:///./data/data.sqlite3
SECRET_KEY=dev-secret-key-change-in-production
ACCESS_TOKEN_EXPIRE_MINUTES=180
```

**Примечание:** Для локальной разработки через Docker вам не нужны настройки для продакшн (BACKEND_DOMAIN, WEBHOOK_DOMAIN, LETSENCRYPT_EMAIL и т.д.).

### Шаг 3: Запуск проекта

```bash
# Запуск всех сервисов
docker compose up --build
```

Или в фоновом режиме:

```bash
# Запуск в фоновом режиме
docker compose up -d --build
```

**Что происходит:**
1. Docker скачивает необходимые образы (если их еще нет)
2. Собирает образы для backend и frontend
3. Создаёт и запускает контейнеры
4. Настраивает сеть между контейнерами

**Время первого запуска:** 5-10 минут (зависит от скорости интернета)

### Шаг 4: Проверка работы

После запуска откройте в браузере:

- **Frontend:** http://localhost:5173
- **Backend API:** http://localhost:8000
- **Backend документация (Swagger):** http://localhost:8000/docs

## Объяснение docker-compose.yml

Файл `docker-compose.yml` описывает все сервисы проекта. Давайте разберём, что делает каждый сервис:

### Backend сервис

```yaml
backend:
  build:
    context: ./backend
    dockerfile: Dockerfile
  container_name: maxtask-backend
  ports:
    - "8000:8000"
  environment:
    - DATABASE_URL=sqlite:///./data.sqlite3
    - SECRET_KEY=${SECRET_KEY:-dev-secret-key-change-in-production}
    - ACCESS_TOKEN_EXPIRE_MINUTES=60
  volumes:
    - ./backend/data.sqlite3:/app/data.sqlite3
  restart: unless-stopped
```

**Что делает:**
- Собирает образ из `backend/Dockerfile`
- Запускает FastAPI сервер на порту 8000
- Подключает базу данных SQLite через volume
- Использует переменные окружения из `.env` или значения по умолчанию

**Порты:**
- `8000:8000` — пробрасывает порт 8000 контейнера на порт 8000 хоста

**Volumes:**
- `./backend/data.sqlite3:/app/data.sqlite3` — монтирует файл базы данных, чтобы данные сохранялись после остановки контейнера

### Frontend сервис

```yaml
frontend:
  build:
    context: ./frontend
    dockerfile: Dockerfile
    args:
      - VITE_API_URL=http://localhost:8000
  container_name: maxtask-frontend
  ports:
    - "80:80"
  depends_on:
    - backend
  restart: unless-stopped
```

**Что делает:**
- Собирает образ из `frontend/Dockerfile`
- Запускает Nginx сервер с собранным React приложением
- Настраивает API URL для подключения к backend

**Порты:**
- `80:80` — пробрасывает порт 80 контейнера на порт 80 хоста
- **Примечание:** В локальной разработке frontend может быть доступен на http://localhost (порт 80) или http://localhost:5173 (если используется dev-сервер Vite)

**Depends_on:**
- Указывает, что frontend должен запускаться после backend

## Управление контейнерами

### Просмотр статуса

```bash
# Просмотр статуса всех контейнеров
docker compose ps
```

### Просмотр логов

```bash
# Логи всех сервисов
docker compose logs -f

# Логи конкретного сервиса
docker compose logs -f backend
docker compose logs -f frontend
```

**Нажмите `Ctrl+C` для выхода из просмотра логов.**

### Остановка контейнеров

```bash
# Остановка всех контейнеров (без удаления)
docker compose stop

# Остановка с удалением контейнеров
docker compose down
```

### Перезапуск контейнеров

```bash
# Перезапуск всех сервисов
docker compose restart

# Перезапуск конкретного сервиса
docker compose restart backend
```

### Пересборка образов

Если вы изменили код и нужно пересобрать образы:

```bash
# Пересборка и перезапуск
docker compose up --build

# Или только пересборка без запуска
docker compose build
```

### Полная очистка

⚠️ **ВНИМАНИЕ:** Это удалит все контейнеры, образы и volumes!

```bash
# Остановка и удаление контейнеров, сетей
docker compose down

# Удаление также volumes (включая базу данных!)
docker compose down -v

# Удаление также образов
docker compose down --rmi all
```

## Отличия от продакшн деплоя

Локальный `docker-compose.yml` отличается от продакшн конфигураций:

| Параметр | Локальная разработка | Продакшн |
|----------|---------------------|----------|
| **Frontend** | Dev-сервер Vite или Nginx | Nginx с собранным приложением |
| **Backend** | Прямой доступ на порту 8000 | Через Nginx reverse proxy |
| **Webhook сервер** | Не запускается | Запускается отдельным контейнером |
| **SSL сертификаты** | Не используются | Автоматически через Let's Encrypt |
| **Volumes** | Локальные файлы | Docker volumes |
| **Переменные окружения** | Минимальные | Полная конфигурация |

## Решение проблем

### Проблема: "Docker не найден" или "docker: command not found"

**Решение:**
1. Убедитесь, что Docker установлен: `docker --version`
2. Если не установлен, скачайте Docker Desktop: https://www.docker.com/get-started
3. Запустите Docker Desktop и дождитесь полной загрузки
4. Перезапустите терминал

### Проблема: "docker compose: command not found"

**Решение:**
1. Проверьте версию: `docker compose version`
2. Если команда не найдена, попробуйте старый синтаксис: `docker-compose` (с дефисом)
3. Или обновите Docker Desktop до последней версии

### Проблема: "Порт 8000 уже занят"

**Решение:**
1. Найдите процесс, использующий порт:
   ```bash
   # Windows
   netstat -ano | findstr :8000
   
   # Linux/Mac
   lsof -i :8000
   ```
2. Остановите процесс или измените порт в `docker-compose.yml`:
   ```yaml
   ports:
     - "8001:8000"  # Используйте порт 8001 на хосте
   ```

### Проблема: "Порт 80 уже занят"

**Решение:**
1. Остановите другие веб-серверы (Apache, Nginx, IIS)
2. Или измените порт в `docker-compose.yml`:
   ```yaml
   ports:
     - "8080:80"  # Используйте порт 8080 на хосте
   ```
3. Тогда frontend будет доступен на http://localhost:8080

### Проблема: "Cannot connect to Docker daemon"

**Решение:**
1. Убедитесь, что Docker Desktop запущен
2. Проверьте статус Docker: `docker ps`
3. Перезапустите Docker Desktop
4. На Linux: убедитесь, что вы в группе `docker`: `sudo usermod -aG docker $USER`

### Проблема: "Build failed" или ошибки при сборке

**Решение:**
1. Проверьте логи сборки:
   ```bash
   docker compose build --no-cache
   ```
2. Убедитесь, что все файлы на месте (Dockerfile, requirements.txt, package.json)
3. Проверьте, что нет синтаксических ошибок в Dockerfile
4. Попробуйте очистить кэш Docker:
   ```bash
   docker system prune -a
   ```

### Проблема: "Database locked" или ошибки БД

**Решение:**
1. Остановите все контейнеры: `docker compose down`
2. Удалите файл базы данных (если можно): `rm backend/data.sqlite3`
3. Запустите заново: `docker compose up --build`

### Проблема: "Frontend не подключается к backend"

**Решение:**
1. Проверьте, что backend запущен: `docker compose ps`
2. Проверьте логи backend: `docker compose logs backend`
3. Убедитесь, что `VITE_API_URL` в frontend указывает на правильный адрес
4. Проверьте, что контейнеры в одной сети (Docker Compose создаёт сеть автоматически)

### Проблема: "Out of memory" или контейнеры падают

**Решение:**
1. Увеличьте память для Docker в настройках Docker Desktop
2. Остановите другие приложения, использующие много памяти
3. Проверьте использование ресурсов: `docker stats`

## Полезные команды

### Просмотр использования ресурсов

```bash
# Использование ресурсов контейнерами
docker stats
```

### Вход в контейнер

```bash
# Вход в контейнер backend
docker compose exec backend bash

# Вход в контейнер frontend
docker compose exec frontend sh
```

### Выполнение команд в контейнере

```bash
# Выполнить команду в контейнере backend
docker compose exec backend python -c "print('Hello')"

# Просмотр файлов в контейнере
docker compose exec backend ls -la
```

### Просмотр volumes

```bash
# Список всех volumes
docker volume ls

# Информация о volume
docker volume inspect <volume_name>
```

## Советы

1. **Используйте фоновый режим:** `docker compose up -d` — контейнеры будут работать в фоне
2. **Следите за логами:** `docker compose logs -f` — полезно для отладки
3. **Не коммитьте .env:** Убедитесь, что `.env` в `.gitignore`
4. **Регулярно обновляйте образы:** `docker compose pull` — обновит базовые образы
5. **Используйте .dockerignore:** Создайте `.dockerignore` в `backend/` и `frontend/` для ускорения сборки

## Чек-лист для первого запуска

- [ ] Docker установлен и запущен
- [ ] Docker Compose установлен
- [ ] Репозиторий клонирован
- [ ] Файл `.env` создан (опционально)
- [ ] Команда `docker compose up --build` выполнена успешно
- [ ] Frontend доступен на http://localhost:5173 (или http://localhost)
- [ ] Backend доступен на http://localhost:8000
- [ ] Swagger документация открывается на http://localhost:8000/docs

---

**Следующие шаги:**
- Для продакшн деплоя см. [DEPLOY.md](DEPLOY.md)
- Для локальной разработки без Docker см. [LOCAL_SETUP.md](LOCAL_SETUP.md)

