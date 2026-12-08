# ArchWay — каркас сайта

## Локальный запуск
1. Установить Hugo (extended-версия): `sudo pacman -S hugo`
2. В папке проекта: `hugo server -D`
3. Открыть http://localhost:1313

## Что где лежит
- `content/guides/` — якорные гайды
- `content/cheatsheets/` — шпаргалки по командам
- `content/news/` — breaking changes и новости месяца
- `layouts/` — шаблоны (baseof, index, single, list, header, footer)
- `assets/css/style.css` — весь стиль сайта

## Публикация
GitHub Actions уже настроен: положите проект в репозиторий,
включите GitHub Pages (Settings → Pages → Source: GitHub Actions).


## Включение комментариев (Giscus)

1. Сделайте репозиторий сайта **публичным** и в его настройках включите раздел Discussions.
2. Установите приложение giscus: https://github.com/apps/giscus
3. Откройте https://giscus.app/ru, введите имя своего репозитория,
   выберите категорию `Announcements` — сервис покажет `repoId` и `categoryId`.
4. В `hugo.toml` внизу раскомментируйте блок `[params.giscus]`
   и подставьте свои значения.
5. Закоммитьте и запушьте — под каждой статьёй появится блок обсуждений.
