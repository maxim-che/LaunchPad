# Создайте файл в /etc/nginx/sites-available/[filename].conf
пример в example.conf

# 1. Включаем конфиг и проверяем синтаксис
sudo ln -s /etc/nginx/sites-available/[filename].conf /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

# 2. Устанавливаем Certbot и автоматически выпускаем HTTPS-сертификаты
sudo apt update && sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d example.ru -d www.example.ru -d api.example.ru
