## Установка и запуск

### 1. Клонировать репозиторий
```bash
git clone https://github.com/skwWe/ServerMonitor.git
cd ServerMonitor
```
### 2. Опубликовать проект
```bash
sudo ln -s /etc/nginx/sites-available/servermonitoringapi /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```
### 3. Скопировать на сервер
```bash
scp -r .\publish\* user@astra-server-ip:/var/www/servermonitoringapi (Вместо @astra-server-ip вставьте ip-адрес твоего сервера)
```
### 4. Переменные окружения
```bash
sudo nano /etc/environment
```
```bash
ASPNETCORE_ENVIRONMENT=Production
ConnectionStrings__ServerMonitoringConnection="Server=localhost;Database=ServerMonitoring;User=sa;Password=YourStrong!Password;" 
(В ConnectionStrings параметры вашего бд)
```

### 5. Создание службы systemd
```bash
sudo nano /etc/systemd/system/servermonitoringapi.service
Содержимое:
[Unit]
Description=Server Monitoring API
After=network.target

[Service]
WorkingDirectory=/var/www/servermonitoringapi
ExecStart=/usr/bin/dotnet /var/www/servermonitoringapi/ServerMonitoringApi.dll
Restart=always
RestartSec=10
KillSignal=SIGINT
SyslogIdentifier=servermonitoringapi
User=www-data
Environment=ASPNETCORE_URLS=http://0.0.0.0:5000

[Install]
WantedBy=multi-user.target
```
### 6. Запуск службы
```bash
sudo systemctl daemon-reload
sudo systemctl enable servermonitoringapi
sudo systemctl start servermonitoringapi
```
Проверка:
```bash
sudo systemctl status servermonitoringapi
```
Просмотр логов:
```bash
journalctl -u servermonitoringapi -f
```
### 7. Настройка Nginx

Установка:
```bash
sudo apt install -y nginx
```
Конфигурация:
```bash
sudo nano /etc/nginx/sites-available/servermonitoringapi
```
Содержимое:
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection keep-alive;
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

Активация конфига:
```bash
sudo ln -s /etc/nginx/sites-available/servermonitoringapi /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```