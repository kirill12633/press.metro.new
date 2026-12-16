# Метро New International — Новостной портал

Новостной сайт проекта **Метро New**. Публикация мировых новостей, технологий, культуры, спорта и погоды. Минималистичный дизайн, автопубликация в Telegram и Discord, тёмная тема.

## Сайт

- **URL:** https://kirill12633.github.io/press.metro.new/
- **Формат изменений:** [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/)
- **Версии:** [Semantic Versioning](https://semver.org/lang/ru/)

## Возможности

### Публичная часть

- **Новости** — мировые события, технологии, культура, спорт, погода
- **LIVE** — прямые трансляции с таймлайном
- **Вертикали** — короткие вертикальные видео (полноэкранный просмотр со свайпом)
- **Репортажи** — видеоматериалы и обзоры
- **Поиск** — по заголовкам и тексту (debounce 300 мс)
- **Фильтры** — по периоду (час / день / неделя) и по рубрике
- **Подписи под фото** — «Фото: …» под обложкой, под `<img>` в теле, в карточках и в «Читать также»
- **Тёмная тема** — `prefers-color-scheme` + ручной переключатель (`data-theme` + `localStorage`)
- **Адаптив** — телефон, планшет, десктоп
- **PWA** — `manifest.json`, `sw.js`, установка на главный экран
- **SEO** — Open Graph, JSON-LD (`NewsArticle`), `canonical`, `robots.txt`, `feed.xml`
- **Счётчик просмотров** — `views` + RPC `increment_view`
- **«Поделиться»** — нативный `navigator.share`, Telegram, VK (для статей и видео)
- **Кнопка «Наверх»** — появляется после 500 px скролла
- **Скелетоны** — для hero, LIVE, новостей, репортажей, вертикалей

### Админ-панель

-
- **Markdown-редактор** — тулбар, предпросмотр, вставка YouTube через `<div class="yt-embed"><iframe …></iframe></div>`
- **Медиа** — загрузка обложки и аватара автора с кроппером (16:9 / 1:1 / 9:16 / свободно)
- **«Автор фото (подпись)»** — опциональное поле, выводится как «Фото: …»
- **Медиатека** — выбор изображений из Storage
- **Планирование** — `scheduled_at`, быстрые слоты (9:00 / 12:00 / 18:00 / через час / завтра)
- **Автопубликация** — Telegram и Discord через Edge Function `publish-news`
- **Календарь** — drag-and-drop новостей между днями
- **Корзина** — мягкое удаление (`deleted_at`), восстановление, автоочистка 30 дней
- **Аналитика** — график публикаций за 30 дней
- **Горячие клавиши** — `N/L/M/V/C/T/A`, `Ctrl+K`, `?`, `Ctrl+S`
- **Черновики** — автосохранение в `localStorage`

## Структура

```
press.metro.new/
├── index.html              # Главная (SPA: главная, статья, видео)
├── style.css               # Стили публичной части
├── manifest.json           # PWA
├── sw.js                   # Service Worker
├── robots.txt              # Индексация
├── feed.xml                # RSS
├── sitemap.xml             # Карта сайта
├── file/
│   └── main.png            # Логотип / иконка
├── world/                  # Мир
├── technologies/           # Технологии
├── culture/                # Культура
├── sport/                  # Спорт
├── weather/                # Погода
├── other/                  # Другое
├── help/
│   ├── about/              # О проекте
│   ├── editorial/          # Редакция
│   ├── contact/            # Контакты
│   ├── terms/              # Условия использования
│   ├── privacy/            # Политика конфиденциальности
│   └── corrections/        # Исправления и источники
├── CHANGELOG.md
├── SECURITY.md
├── LICENSE
└── README.md
```

## Технологии

- **HTML5 + CSS3 + Vanilla JS** — без фреймворков и сборщика
- **Supabase** — Postgres, Auth (MFA), Storage, Edge Functions
- **GitHub Pages** — хостинг
- **Inter** — шрифт
- **Marked + DOMPurify** — Markdown с безопасным рендерингом
- **Cropper.js** — кроппер изображений в админке
- **YouTube** — встраивание видео (`www.youtube.com/embed`, `mute=1`, `playsinline=1`)

## Лицензия

См. [LICENSE](LICENSE).

## Безопасность

См. [SECURITY.md](SECURITY.md).

## Контакты

- Telegram: https://t.me/Metro_New_Official
- Discord: https://discord.com/invite/WjGZBs3HMX
- YouTube: https://www.youtube.com/@Metro-RP-NEW-Roblox
- Roblox: https://www.roblox.com/groups/34820737/RP-NEW
