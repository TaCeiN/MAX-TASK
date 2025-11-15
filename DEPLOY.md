# Деплой на сервер

Полная инструкция по деплою проекта на продакшн сервер. Проект поддерживает два варианта деплоя фронтенда: с автоматическим деплоем на GitHub Pages и с ручным деплоем.

**Предполагается, что:**
- ✅ Docker и Docker Compose уже установлены на вашем сервере
- ✅ У вас есть VPS с публичным IP адресом
- ✅ У вас есть домен (или поддомены) для backend и webhook

---

## Содержание

1. [Подготовка к деплою](#подготовка-к-деплою)
   - [Клонирование репозитория](#клонирование-репозитория)
   - [Подготовка переменных окружения](#подготовка-переменных-окружения)
   - [Настройка DNS записей](#настройка-dns-записей)
   - [Настройка Firewall](#настройка-firewall)
2. [Раздел 1: Деплой с автоматическим GitHub Pages](#раздел-1-деплой-с-автоматическим-github-pages)
3. [Раздел 2: Деплой без GitHub (ручной деплой фронтенда)](#раздел-2-деплой-без-github-ручной-деплой-фронтенда)
4. [Проверка работы](#проверка-работы)
5. [Управление после деплоя](#управление-после-деплоя)
6. [Устранение проблем](#устранение-проблем)
7. [Чек-лист перед деплоем](#чек-лист-перед-деплоем)

---

## Подготовка к деплою

### Клонирование репозитория

#### Шаг 1: Подключитесь к вашему VPS

```bash
# Подключитесь к серверу через SSH
ssh user@your-vps-ip
```

#### Шаг 2: Клонируйте репозиторий

```bash
# Перейдите в нужную директорию (например, /opt или /home/user)
cd /opt

# Клонируйте репозиторий
git clone https://github.com/TaCeiN/MAX-TASK

# Перейдите в директорию проекта
cd MAX-TASK
```

**Пример:**
```bash
cd /opt
git clone https://github.com/TaCeiN/MAX-TASK
cd MAX-TASK
```

#### Шаг 3: Проверьте структуру проекта

```bash
# Убедитесь, что все файлы на месте
ls -la

# Должны быть видны:
# - backend/
# - frontend/
# - docker-compose.manual.yml
# - docker-compose.github.yml
# - env.example
# - deploy-github.sh
# - deploy-manual.sh
```

---

### Подготовка переменных окружения

#### Шаг 1: Создайте файл .env

```bash
# Скопируйте пример файла
cp env.example .env

# Откройте файл для редактирования
nano .env
# или
vim .env
```

#### Шаг 2: Получите токен бота Max Bot

1. Откройте MAX и найдите бота: [@MasterBot]
2. Создайте бота или получите токен существующего бота
3. Скопируйте токен (формат: `1234567890:ABCdefGHIjklMNOpqrsTUVwxyz`)

#### Шаг 3: Сгенерируйте SECRET_KEY

**Вариант 1: Python (если установлен)**
```bash
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

**Вариант 2: OpenSSL (рекомендуется)**
```bash
openssl rand -base64 32
```

**Вариант 3: /dev/urandom (Linux)**
```bash
cat /dev/urandom | tr -dc 'a-zA-Z0-9' | fold -w 32 | head -n 1
```

**Скопируйте сгенерированный ключ** - он понадобится в следующем шаге.

#### Шаг 4: Заполните обязательные переменные в .env

Откройте файл `.env` и заполните следующие переменные:

**Обязательные для всех вариантов:**

```env
# Токен бота (получите от @MasterBot)
MAX_BOT_TOKEN=ваш_токен_бота_здесь

# Домены (замените на ваши)
BACKEND_DOMAIN=backend.devcore.com.ru
WEBHOOK_DOMAIN=webhook.devcore.com.ru

# URL (должны начинаться с https://)
BACKEND_URL=https://backend.devcore.com.ru
WEBHOOK_URL=https://webhook.devcore.com.ru

# Секретный ключ (сгенерируйте как описано выше)
SECRET_KEY=ваш_сгенерированный_ключ_здесь

# Email для Let's Encrypt (для получения SSL сертификатов)
LETSENCRYPT_EMAIL=your-email@example.com
```

**Дополнительные настройки (опционально):**

```env
# Время до удаления уведомления после прочтения (в секундах)
NOTIFICATION_DELETE_AFTER_READ_SECONDS=43200

# URL изображения для уведомлений (опционально)
NOTIFICATION_IMAGE_URL=https://example.com/image.png

# Срок действия JWT токена (в минутах)
ACCESS_TOKEN_EXPIRE_MINUTES=180
```

**Только для Раздела 1 (GitHub Pages):**

```env
# GitHub Personal Access Token
GITHUB_TOKEN=ваш_github_token_здесь

# Репозиторий GitHub Pages
GITHUB_REPO=username/repository

# GitHub пользователь
GITHUB_USER=username

# GitHub email
GITHUB_EMAIL=your-email@example.com
```

#### Шаг 5: Создание GitHub Personal Access Token (только для Раздела 1)

Если вы выбрали деплой с GitHub Pages:

1. Перейдите на GitHub: https://github.com/settings/tokens
2. Нажмите **"Generate new token"** → **"Generate new token (classic)"**
3. Назовите токен (например: "GitHub Pages Deploy")
4. Выберите срок действия:
   - **"No expiration"** (рекомендуется для production)
   - Или **"90 days"** (для тестирования)
5. Выберите права доступа:
   - ✅ **`repo`** (полный доступ к репозиториям)
   - Или минимум: **`public_repo`** (если репозиторий публичный)
6. Нажмите **"Generate token"**
7. **Скопируйте токен сразу!** (он больше не будет показан)
8. Вставьте токен в `.env` файл в переменную `GITHUB_TOKEN`

#### Шаг 6: Сохраните файл .env

```bash
# Если использовали nano:
# Нажмите Ctrl+O для сохранения, Enter для подтверждения, Ctrl+X для выхода

# Если использовали vim:
# Нажмите Esc, затем :wq и Enter для сохранения и выхода
```

#### Шаг 7: Проверьте, что .env не попадёт в git

```bash
# Убедитесь, что .env в .gitignore
grep -q "^\.env$" .gitignore && echo "✅ .env уже в .gitignore" || echo ".env" >> .gitignore
```

---

### Настройка DNS записей

#### Шаг 1: Узнайте IP адрес вашего VPS

```bash
# На вашем VPS выполните:
curl ifconfig.me
# или
hostname -I
```

**Скопируйте IP адрес** - он понадобится для настройки DNS.

#### Шаг 2: Настройте DNS записи в панели управления доменом

1. Войдите в панель управления вашим доменом (где вы покупали домен)
2. Найдите раздел **"DNS Management"** или **"Управление DNS"**
3. Добавьте **A-записи**:

   | Тип | Имя (Host) | Значение (Value) | TTL |
   |-----|------------|------------------|-----|
   | A   | backend | IP_ВАШЕГО_VPS | 3600 |
   | A   | webhook | IP_ВАШЕГО_VPS | 3600 |

   **Пример:**
   - Если ваш домен: `devcore.com.ru`
   - И IP VPS: `123.45.67.89`
   - То записи будут:
     - `backend.devcore.com.ru` → `123.45.67.89`
     - `webhook.devcore.com.ru` → `123.45.67.89`

4. **Сохраните изменения**

#### Шаг 3: Дождитесь распространения DNS

```bash
# Проверьте, что DNS записи резолвятся
nslookup backend.devcore.com.ru
nslookup webhook.devcore.com.ru

# Или используйте dig (если установлен)
dig backend.devcore.com.ru +short
dig webhook.devcore.com.ru +short
```

**Важно:** 
- DNS записи могут распространяться от нескольких минут до 24 часов
- Не запускайте деплой, пока DNS записи не резолвятся на правильный IP
- Без настроенных DNS записей SSL сертификаты не будут получены!

---

### Настройка Firewall

#### Автоматическая настройка (рекомендуется)

```bash
# Сделайте скрипт исполняемым
chmod +x setup-firewall.sh

# Запустите скрипт (требует sudo)
sudo ./setup-firewall.sh
```

Скрипт автоматически:
- Определит тип firewall (UFW, firewalld, или iptables)
- Откроет порты 80 (HTTP) и 443 (HTTPS)
- Настроит правила firewall

#### Ручная настройка (если автоматическая не работает)

**UFW (Ubuntu/Debian):**

```bash
# Откройте порты
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 22/tcp  # SSH (если еще не открыт)

# Проверьте статус
sudo ufw status

# Если firewall не активен, включите его
sudo ufw enable
```

**firewalld (CentOS/RHEL):**

```bash
# Откройте порты
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload

# Проверьте статус
sudo firewall-cmd --list-all
```

**iptables (если используется напрямую):**

```bash
# Откройте порты
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# Сохраните правила (зависит от дистрибутива)
# Ubuntu/Debian:
sudo iptables-save > /etc/iptables/rules.v4

# CentOS/RHEL:
sudo service iptables save
```

---

## Раздел 1: Деплой с автоматическим GitHub Pages

### Преимущества

- ✅ Автоматический деплой фронтенда на GitHub Pages
- ✅ Бесплатный хостинг на GitHub Pages
- ✅ Автоматическое обновление при каждом деплое
- ✅ Не нужно настраивать отдельный хостинг для фронтенда

### Требования

- GitHub аккаунт
- GitHub Personal Access Token (создан в разделе "Подготовка")
- Репозиторий для GitHub Pages (например: `username/username.github.io`)

### Пошаговая инструкция

#### Шаг 1: Сделайте скрипт исполняемым

```bash
chmod +x deploy-github.sh
```

#### Шаг 2: Запустите деплой

```bash
./deploy-github.sh
```

**Что происходит:**
1. ✅ Проверка наличия `.env` файла
2. ✅ Проверка всех обязательных переменных (включая `GITHUB_TOKEN`)
3. ✅ Запуск nginx-proxy и letsencrypt контейнеров
4. ✅ Сборка и запуск backend и webhook контейнеров
5. ✅ Сборка фронтенда с правильными адресами из `.env`
6. ✅ Автоматический деплой фронтенда на GitHub Pages
7. ✅ Автоматическая подписка на webhooks
8. ✅ Получение SSL сертификатов (может занять несколько минут)

**Время выполнения:** 5-15 минут (в зависимости от скорости интернета и сервера)

#### Шаг 3: Следите за логами

Скрипт покажет статус каждого этапа. Если что-то пойдёт не так, вы увидите ошибку.

### Проверка работы

После успешного деплоя:

1. **Проверьте статус контейнеров:**
   ```bash
   docker compose -f docker-compose.github.yml ps
   ```
   Все контейнеры должны быть в статусе "Up" или "running".

2. **Проверьте health endpoints:**
   ```bash
   curl https://backend.devcore.com.ru/health
   curl https://webhook.devcore.com.ru/health
   ```
   Должен вернуться `{"status":"ok"}` или `{"status":"healthy"}`.

3. **Проверьте фронтенд:**
   - Откройте в браузере: `https://username.github.io` (где `username` - ваш GitHub username)
   - Фронтенд должен загрузиться и работать

4. **Проверьте SSL сертификаты:**
   - В адресной строке должен быть замок 🔒
   - Сертификат должен быть валидным

**Примечание:** Первое получение SSL сертификатов может занять 5-10 минут. Если сертификаты ещё не получены, проверьте логи letsencrypt:
```bash
docker compose -f docker-compose.github.yml logs letsencrypt
```

---

## Раздел 2: Деплой без GitHub (ручной деплой фронтенда)

### Преимущества

- ✅ Полный контроль над деплоем фронтенда
- ✅ Можно использовать любой хостинг (VPS, CDN, статический хостинг)
- ✅ Не требует GitHub токена
- ✅ Можно использовать собственный домен для фронтенда

### Требования

- Собственный хостинг для фронтенда (VPS, CDN, или статический хостинг)
- Возможность загружать файлы на хостинг (FTP, SFTP, или другой способ)

### Пошаговая инструкция

#### Шаг 1: Сделайте скрипт исполняемым

```bash
chmod +x deploy-manual.sh
```

#### Шаг 2: Запустите сборку и деплой

```bash
./deploy-manual.sh
```

**Что происходит:**
1. ✅ Проверка наличия `.env` файла
2. ✅ Проверка всех обязательных переменных (без `GITHUB_TOKEN`)
3. ✅ Сборка фронтенда с правильными адресами из `.env`
4. ✅ Сохранение собранных файлов в Docker volume `frontend-build`
5. ✅ Запуск nginx-proxy и letsencrypt контейнеров
6. ✅ Сборка и запуск backend и webhook контейнеров
7. ✅ Автоматическая подписка на webhooks
8. ✅ Получение SSL сертификатов (может занять несколько минут)

#### Шаг 3: Скопируйте файлы фронтенда из volume

После успешной сборки скопируйте файлы для ручного деплоя:

```bash
# Создайте директорию для файлов
mkdir -p frontend-dist

# Скопируйте файлы из Docker volume
docker run --rm \
  -v max-task_frontend-build:/source \
  -v $(pwd)/frontend-dist:/dest \
  alpine sh -c 'cp -r /source/* /dest/'

# Проверьте, что файлы скопированы
ls -la frontend-dist/
```

**Теперь загрузите содержимое `frontend-dist/` на ваш хостинг:**
- Через FTP/SFTP
- Через панель управления хостингом
- Через любой другой способ загрузки файлов

**Важно:** Убедитесь, что на вашем хостинге настроен правильный `index.html` для SPA (Single Page Application), чтобы все маршруты работали корректно.

### Проверка работы

После успешного деплоя:

1. **Проверьте статус контейнеров:**
   ```bash
   docker compose -f docker-compose.manual.yml ps
   ```
   Все контейнеры должны быть в статусе "Up" или "running".

2. **Проверьте health endpoints:**
   ```bash
   curl https://backend.devcore.com.ru/health
   curl https://webhook.devcore.com.ru/health
   ```
   Должен вернуться `{"status":"ok"}` или `{"status":"healthy"}`.

3. **Проверьте фронтенд:**
   - Откройте URL вашего хостинга, где вы загрузили файлы
   - Фронтенд должен загрузиться и работать

4. **Проверьте SSL сертификаты:**
   - В адресной строке должен быть замок 🔒
   - Сертификат должен быть валидным

---

## Проверка работы

### Проверка статуса контейнеров

```bash
# Для варианта с GitHub Pages
docker compose -f docker-compose.github.yml ps

# Для варианта без GitHub
docker compose -f docker-compose.manual.yml ps
```

**Все контейнеры должны быть в статусе "Up" или "running":**
- `nginx-proxy` - Up
- `nginx-letsencrypt` - Up
- `max-task-backend` - Up
- `max-task-webhook` - Up
- `max-task-frontend-deploy` (только вариант 1) - Exited (0) - это нормально

### Проверка логов

```bash
# Просмотр всех логов
docker compose -f docker-compose.github.yml logs -f
# или
docker compose -f docker-compose.manual.yml logs -f

# Или логов конкретного сервиса
docker compose -f docker-compose.github.yml logs backend
docker compose -f docker-compose.github.yml logs webhook
docker compose -f docker-compose.github.yml logs letsencrypt
```

**Нажмите Ctrl+C для выхода из просмотра логов.**

### Проверка health endpoints

```bash
# Проверка backend
curl https://backend.devcore.com.ru/health

# Проверка webhook
curl https://webhook.devcore.com.ru/health
```

**Ожидаемый ответ:** `{"status":"ok"}` или `{"status":"healthy"}`

### Проверка SSL сертификатов

```bash
# Проверка сертификата backend
openssl s_client -connect backend.devcore.com.ru:443 -servername backend.devcore.com.ru < /dev/null 2>/dev/null | openssl x509 -noout -dates

# Проверка сертификата webhook
openssl s_client -connect webhook.devcore.com.ru:443 -servername webhook.devcore.com.ru < /dev/null 2>/dev/null | openssl x509 -noout -dates
```

**Или просто откройте в браузере:**
- https://backend.devcore.com.ru/health
- https://webhook.devcore.com.ru/health

**Проверьте:**
- ✅ В адресной строке должен быть замок 🔒
- ✅ Сертификат должен быть валидным
- ✅ Не должно быть предупреждений о безопасности

### Проверка работы мини-приложения

1. Откройте мини-приложение в Max боте
2. Попробуйте войти в аккаунт
3. Проверьте, что данные загружаются
4. Проверьте основные функции

---

## Управление после деплоя

### Просмотр статуса

```bash
# Вариант 1 (GitHub Pages)
docker compose -f docker-compose.github.yml ps

# Вариант 2 (Ручной деплой)
docker compose -f docker-compose.manual.yml ps
```

### Просмотр логов

```bash
# Все логи
docker compose -f docker-compose.github.yml logs -f

# Конкретный сервис
docker compose -f docker-compose.github.yml logs -f backend
docker compose -f docker-compose.github.yml logs -f webhook
```

### Перезапуск сервисов

```bash
# Перезапуск всех сервисов
docker compose -f docker-compose.github.yml restart

# Перезапуск конкретного сервиса
docker compose -f docker-compose.github.yml restart backend
```

### Остановка сервисов

```bash
# Остановка всех сервисов (без удаления)
docker compose -f docker-compose.github.yml stop

# Остановка с удалением контейнеров
docker compose -f docker-compose.github.yml down
```

### Полная остановка с удалением данных

⚠️ **ВНИМАНИЕ:** Это удалит базу данных и все данные!

```bash
# Остановка с удалением контейнеров и volumes
docker compose -f docker-compose.github.yml down -v
```

### Обновление кода

```bash
# 1. Остановите сервисы
docker compose -f docker-compose.github.yml down

# 2. Обновите код из репозитория
git pull

# 3. Пересоберите и запустите заново
./deploy-github.sh
# или
./deploy-manual.sh
```

---

## Устранение проблем

### Проблема: "MAX_BOT_TOKEN is not set"

**Решение:**
```bash
# Проверьте, что .env файл существует
ls -la .env

# Проверьте, что переменная установлена
grep MAX_BOT_TOKEN .env

# Если переменной нет, добавьте её в .env
nano .env
```

### Проблема: "SECRET_KEY is not set"

**Решение:**
```bash
# Сгенерируйте новый ключ
openssl rand -base64 32

# Добавьте его в .env
nano .env
# Добавьте строку: SECRET_KEY=сгенерированный_ключ
```

### Проблема: "GITHUB_TOKEN is not set" (только для Раздела 1)

**Решение:**
1. Создайте GitHub Personal Access Token (см. раздел "Подготовка")
2. Добавьте его в `.env` файл:
   ```bash
   nano .env
   # Добавьте: GITHUB_TOKEN=ваш_токен
   ```

### Проблема: SSL сертификаты не получены

**Проверьте:**

1. **DNS записи настроены:**
   ```bash
   nslookup backend.devcore.com.ru
   nslookup webhook.devcore.com.ru
   ```
   Должны резолвиться на IP вашего VPS.

2. **Порты открыты:**
   ```bash
   # Проверьте firewall
   sudo ufw status
   # или
   sudo firewall-cmd --list-all
   ```
   Порты 80 и 443 должны быть открыты.

3. **Логи letsencrypt:**
   ```bash
   docker compose -f docker-compose.github.yml logs letsencrypt
   ```
   Ищите ошибки в логах.

4. **Домены доступны из интернета:**
   ```bash
   # С другого компьютера проверьте
   curl -I http://backend.devcore.com.ru
   ```
   Должен вернуться ответ от сервера.

**Решение:**
- Убедитесь, что DNS записи настроены и резолвятся
- Проверьте, что порты 80 и 443 открыты в firewall
- Дождитесь распространения DNS (может занять до 24 часов)
- Проверьте, что в `.env` указан правильный `LETSENCRYPT_EMAIL`

### Проблема: "502 Bad Gateway" или "Connection refused"

**Проверьте:**

1. **Контейнеры запущены:**
   ```bash
   docker compose -f docker-compose.github.yml ps
   ```
   Все контейнеры должны быть в статусе "Up".

2. **Логи контейнеров:**
   ```bash
   docker compose -f docker-compose.github.yml logs backend
   docker compose -f docker-compose.github.yml logs webhook
   ```
   Ищите ошибки в логах.

3. **Контейнеры в одной сети:**
   ```bash
   docker network inspect max-task-network
   ```
   Все контейнеры должны быть в сети `max-task-network`.

**Решение:**
- Перезапустите контейнеры:
  ```bash
  docker compose -f docker-compose.github.yml restart
  ```
- Если не помогло, пересоберите:
  ```bash
  docker compose -f docker-compose.github.yml down
  ./deploy-github.sh
  ```

### Проблема: "Database locked"

**Решение:**
```bash
# Остановите все контейнеры
docker compose -f docker-compose.github.yml down

# Подождите несколько секунд
sleep 5

# Запустите заново
./deploy-github.sh
```

### Проблема: Фронтенд не подключается к backend

**Проверьте:**

1. **VITE_API_URL в собранном фронтенде:**
   - Для варианта 1 - проверьте в GitHub Pages
   - Для варианта 2 - проверьте в собранных файлах
   ```bash
   grep -r "backend-devcore-max" frontend-dist/
   ```

2. **CORS настройки:**
   - Backend должен разрешать запросы с домена фронтенда
   - Проверьте логи backend на наличие CORS ошибок

**Решение:**
- Убедитесь, что `BACKEND_URL` в `.env` правильный
- Пересоберите фронтенд:
  ```bash
  docker compose -f docker-compose.github.yml down
  ./deploy-github.sh
  ```

### Проблема: Webhook не работает

**Проверьте:**

1. **Webhook подписан:**
   ```bash
   docker compose -f docker-compose.github.yml logs webhook | grep -i "subscribe\|webhook"
   ```
   Должны быть сообщения об успешной подписке.

2. **WEBHOOK_URL доступен:**
   ```bash
   curl https://webhook.devcore.com.ru/health
   ```
   Должен вернуться `{"status":"ok"}`.

**Решение:**
- Проверьте, что `WEBHOOK_URL` в `.env` правильный
- Убедитесь, что webhook сервер запущен
- Проверьте логи webhook на наличие ошибок

---

## Чек-лист перед деплоем

Перед запуском деплоя убедитесь, что:

- [ ] Репозиторий клонирован
- [ ] Файл `.env` создан и заполнен
- [ ] `MAX_BOT_TOKEN` получен и добавлен в `.env`
- [ ] `SECRET_KEY` сгенерирован и добавлен в `.env`
- [ ] DNS записи настроены и резолвятся
- [ ] Порты 80 и 443 открыты в firewall
- [ ] Для Раздела 1: GitHub токен создан и добавлен в `.env`
- [ ] Все домены в `.env` указаны правильно
- [ ] `LETSENCRYPT_EMAIL` указан правильно

---

## Готово!

После успешного деплоя ваше приложение будет доступно:

- **Backend API:** `https://backend.devcore.com.ru`
- **Webhook:** `https://webhook.devcore.com.ru`
- **Frontend:** 
  - Раздел 1: `https://username.github.io` (GitHub Pages)
  - Раздел 2: ваш хостинг

Все сервисы будут автоматически перезапускаться при перезагрузке сервера благодаря `restart: unless-stopped`.

SSL сертификаты будут автоматически обновляться до истечения срока действия.

---

## Дополнительная информация

### Разница между DOMAIN и URL переменными

**DOMAIN переменные** (`BACKEND_DOMAIN`, `WEBHOOK_DOMAIN`):
- Используются nginx-proxy для автоматической настройки reverse proxy
- Используются Let's Encrypt для получения SSL сертификатов
- Должны содержать ТОЛЬКО доменное имя (без протокола и пути)
- Пример: `backend.example.com`

**URL переменные** (`BACKEND_URL`, `WEBHOOK_URL`):
- Используются в коде приложения для подключения к API
- Используются при сборке фронтенда
- Должны содержать ПОЛНЫЙ URL с протоколом (https://)
- Пример: `https://backend.example.com`

**ОБА набора переменных ОБЯЗАТЕЛЬНЫ** и должны соответствовать друг другу!

### Архитектура проекта

Проект использует автоматическую настройку через Docker:

1. **nginx-proxy** - автоматически настраивает reverse proxy для всех контейнеров
2. **letsencrypt** - автоматически получает и обновляет SSL сертификаты
3. **backend** - FastAPI сервер на порту 8000
4. **webhook** - Webhook сервер на порту 8080
5. **frontend** - React приложение (деплоится на GitHub Pages или вручную)

### База данных

- Используется SQLite
- Файл БД: `data.sqlite3` в Docker volume `backend-data`
- Backend и webhook используют один общий файл БД
- SQLite поддерживает concurrent access

### Автоматическая подписка на webhooks

При старте webhook контейнера автоматически:
1. Проверяется наличие `MAX_BOT_TOKEN`
2. Проверяются текущие подписки
3. Удаляется старая подписка (если существует)
4. Создаётся новая подписка на `WEBHOOK_URL`
5. Запускается webhook сервер

### Безопасность

⚠️ **Важно:**
- Никогда не коммитьте `.env` в git
- Не показывайте токены в логах или консоли
- Используйте токены с минимальными необходимыми правами
- Регулярно обновляйте токены (рекомендуется каждые 90 дней)
- Используйте уникальный `SECRET_KEY` для каждого окружения

---

## Поддержка

Если у вас возникли проблемы, которые не описаны в этом документе:

1. Проверьте логи контейнеров
2. Проверьте раздел "Устранение проблем"
3. Убедитесь, что все шаги выполнены правильно
4. Проверьте документацию Docker и используемых сервисов

