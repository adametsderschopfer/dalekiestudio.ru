# Далекие

Сайт студии [dalekiestudio.ru](https://dalekiestudio.ru/) на Nuxt и Vue.

## Локальный запуск

Используйте Node.js 24. Установите зависимости и запустите сервер.

```sh
npm ci
npm run dev
```

## Публикация

После отправки изменений в ветку `main` GitHub Actions проверяет код, собирает сайт и публикует его на GitHub Pages.
Команда `npm run generate` создаёт статические файлы в `.output/public`.
