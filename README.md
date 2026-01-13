# 3DPrintHub - Маркетплейс 3D-товаров

## Описание проекта
3DPrintHub - это безопасная, масштабируемая и функциональная платформа для продажи 3D-товаров с системой личных кабинетов для пользователей, покупателей и продавцов.

## Технологический стек
- **Бэкенд**: Node.js + Express.js
- **Фронтенд**: React.js (SPA для панелей управления) + классический шаблонизатор для публичной части
- **База данных**: PostgreSQL
- **Кэширование**: Redis
- **Хранилище файлов**: S3-совместимое облако
- **Поиск**: Elasticsearch
- **Очереди задач**: Bull Queue (Redis)
- **Аутентификация**: JWT
- **Платежи**: ЮKassa/Stripe интеграция

## Структура проекта
```
3dprinthub/
├── backend/                 # Node.js API сервер
├── frontend/               # React.js приложение
├── database/               # Миграции и схемы БД
├── docker/                 # Docker конфигурации
├── docs/                   # Документация
└── scripts/                # Скрипты для развертывания
```

## 🚀 Установка на VDS сервер

### Требования к серверу
- **ОС**: Ubuntu 20.04+ / CentOS 8+ / Debian 11+
- **RAM**: Минимум 4GB, рекомендуется 8GB+
- **CPU**: Минимум 2 ядра, рекомендуется 4+
- **Хранилище**: Минимум 50GB SSD
- **Node.js**: 18.x+
- **Docker**: 20.10+
- **Docker Compose**: 2.0+

### 1. Подготовка сервера

```bash
# Обновление системы
sudo apt update && sudo apt upgrade -y

# Установка необходимых пакетов
sudo apt install -y curl wget git nginx certbot python3-certbot-nginx

# Установка Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER

# Установка Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Перезагрузка для применения прав Docker
sudo reboot
```

### 2. Развертывание проекта

```bash
# Клонирование репозитория
git clone https://github.com/your-username/3dprinthub.git
cd 3dprinthub

# Копирование файла окружения
cp .env.example .env

# Редактирование переменных окружения
nano .env
```

### 3. Настройка переменных окружения (.env)

```bash
# База данных
DB_HOST=localhost
DB_PORT=5432
DB_NAME=3dprinthub
DB_USER=postgres
DB_PASSWORD=your_secure_password

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=your_redis_password

# JWT
JWT_SECRET=your_jwt_secret_key_here
JWT_REFRESH_SECRET=your_refresh_secret_key_here

# Email (настройки SMTP)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password

# S3 хранилище (MinIO или AWS S3)
S3_ENDPOINT=localhost:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
S3_BUCKET=3dprinthub-files
S3_REGION=us-east-1

# Платежи (ЮKassa)
YOOKASSA_SHOP_ID=your_shop_id
YOOKASSA_SECRET_KEY=your_secret_key

# Приложение
NODE_ENV=production
PORT=3000
FRONTEND_URL=https://your-domain.com
BACKEND_URL=https://api.your-domain.com
```

### 4. Запуск сервисов

```bash
# Запуск Docker контейнеров
docker-compose up -d

# Ожидание запуска баз данных (30 секунд)
sleep 30

# Запуск миграций базы данных
npm run migrate

# Создание индексов Elasticsearch
npm run elasticsearch:init

# Сборка фронтенда
cd frontend
npm run build
cd ..

# Запуск приложения в production режиме
npm start
```

### 5. Настройка Nginx

Создайте файл конфигурации Nginx:

```bash
sudo nano /etc/nginx/sites-available/3dprinthub
```

```nginx
server {
    listen 80;
    server_name your-domain.com www.your-domain.com;
    
    # Редирект на HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name your-domain.com www.your-domain.com;
    
    # SSL сертификаты (Let's Encrypt)
    ssl_certificate /etc/letsencrypt/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;
    
    # Настройки SSL
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    
    # Безопасность
    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    
    # Фронтенд (статические файлы)
    location / {
        root /home/user/3dprinthub/frontend/build;
        index index.html;
        try_files $uri $uri/ /index.html;
        
        # Кэширование статических файлов
        location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }
    }
    
    # API бэкенда
    location /api/ {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
        
        # Таймауты
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
    
    # WebSocket (если используется)
    location /socket.io/ {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 6. Получение SSL сертификата

```bash
# Получение сертификата Let's Encrypt
sudo certbot --nginx -d your-domain.com -d www.your-domain.com

# Активация конфигурации
sudo ln -s /etc/nginx/sites-available/3dprinthub /etc/nginx/sites-enabled/

# Проверка конфигурации Nginx
sudo nginx -t

# Перезапуск Nginx
sudo systemctl restart nginx
```

### 7. Настройка автозапуска

Создайте systemd сервис для приложения:

```bash
sudo nano /etc/systemd/system/3dprinthub.service
```

```ini
[Unit]
Description=3DPrintHub Application
After=network.target docker.service

[Service]
Type=simple
User=user
WorkingDirectory=/home/user/3dprinthub
Environment=NODE_ENV=production
ExecStart=/usr/bin/npm start
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
# Активация и запуск сервиса
sudo systemctl enable 3dprinthub
sudo systemctl start 3dprinthub

# Проверка статуса
sudo systemctl status 3dprinthub
```

### 8. Мониторинг и логи

```bash
# Просмотр логов приложения
sudo journalctl -u 3dprinthub -f

# Просмотр логов Docker
docker-compose logs -f

# Просмотр логов Nginx
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

### 9. Обновление проекта

```bash
# Переход в директорию проекта
cd /home/user/3dprinthub

# Получение обновлений
git pull origin main

# Обновление зависимостей
npm install
cd frontend && npm install && cd ..

# Сборка фронтенда
cd frontend && npm run build && cd ..

# Запуск миграций
npm run migrate

# Перезапуск приложения
sudo systemctl restart 3dprinthub
```

### 10. Резервное копирование

Создайте скрипт для резервного копирования:

```bash
nano backup.sh
```

```bash
#!/bin/bash

BACKUP_DIR="/home/user/backups"
DATE=$(date +%Y%m%d_%H%M%S)
DB_NAME="3dprinthub"

# Создание директории для бэкапов
mkdir -p $BACKUP_DIR

# Бэкап базы данных
docker exec 3dprinthub_postgres_1 pg_dump -U postgres $DB_NAME > $BACKUP_DIR/db_$DATE.sql

# Бэкап файлов
tar -czf $BACKUP_DIR/files_$DATE.tar.gz /home/user/3dprinthub/uploads/

# Удаление старых бэкапов (старше 7 дней)
find $BACKUP_DIR -name "*.sql" -mtime +7 -delete
find $BACKUP_DIR -name "*.tar.gz" -mtime +7 -delete

echo "Backup completed: $DATE"
```

```bash
# Сделать скрипт исполняемым
chmod +x backup.sh

# Добавить в cron для ежедневного выполнения
crontab -e
# Добавить строку:
# 0 2 * * * /home/user/3dprinthub/backup.sh
```

## 🛠️ Локальная разработка

1. Клонировать репозиторий
2. Установить зависимости: `npm run install:all`
3. Настроить переменные окружения (см. .env.example)
4. Запустить Docker: `docker-compose up -d`
5. Запустить миграции: `npm run migrate`
6. Запустить приложение: `npm run dev`

## 📚 Документация
- [API документация](./docs/api.md)
- [Архитектура](./docs/architecture.md)
- [Развертывание](./docs/deployment.md)

## 📄 Лицензия
MIT
