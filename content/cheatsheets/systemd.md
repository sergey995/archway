---
title: 'Шпаргалка по systemd'
summary: 'Сервисы, автозагрузка, логи и journalctl.'
---

```bash
# статус и управление сервисом
systemctl status nginx
sudo systemctl restart nginx

# включить автозапуск
sudo systemctl enable --now nginx

# логи сервиса с момента загрузки
journalctl -u nginx -b
```
