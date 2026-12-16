# Безопасность

## Поддерживаемые версии

| Версия | Поддержка |
|--------|-----------|
| 2.0.x  | ✅        |
| 1.x    | ❌        |

## Что можно

- Читать сайт, статьи, видео, вертикали и репортажи — открыто для всех.
- Использовать материалы в личных и некоммерческих целях (см. `LICENSE`).
- Цитировать с указанием источника.
- Пользоваться поиском, фильтрами, PWA, RSS.
- Сообщать об ошибках и уязвимостях (см. ниже).

## Что лежит публично

- `index.html`, `style.css`, `manifest.json`, `sw.js`, `robots.txt`, `feed.xml`, `sitemap.xml`
- Каталоги рубрик (`world/`, `technologies/`, `culture/`, `sport/`, `weather/`, `other/`)
- `help/` (о проекте, редакция, контакты, условия, политика, исправления)
- `file/main.png` (логотип)
- `SUPABASE_URL` и `SUPABASE_ANON_KEY` в исходниках — это **ожидаемо** и **безопасно** для Supabase: anon-ключ публичный, доступ ограничен RLS-политиками.

## Что НЕ лежит публично

- Черновики (`status != 'published'`) и удалённые (`deleted_at is not null`) новости.
- `SUPABASE_SERVICE_ROLE_KEY` и ключи Edge Functions.
- Список администраторов (`admins`) — только `authenticated`.
- Настройки (`app_settings`) — `select` только `authenticated`.
- Загрузки в Storage вне публичных бакетов.

## Что нельзя

- Читать черновики и удалённые новости через anon-ключ (RLS не даёт).
- Входить в админку без 2FA (AAL2).
- Публиковать, редактировать и удалять новости без роли `admin`.
- Выдавать материалы за свои / удалять подписи «Фото: …» и ссылки на источники.
- Использовать материалы в коммерческих целях без разрешения.

## Как сообщить об уязвимости

Не создавайте публичных issue.

1. Напишите в Telegram: [@Metro_New_Official](https://t.me/Metro_New_Official) или на почту **metro.new.help@gmail.com**.
2. Укажите:
   - версию (`CHANGELOG.md`),
   - шаги воспроизведения,
   - ожидаемое и фактическое поведение,
   - скриншот/лог (если есть).
3. Ответим в течение 72 часов и согласуем срок раскрытия.

## Что считается уязвимостью

- Обход RLS (чтение черновиков, чужих данных)
- Обход 2FA / вход без AAL2 в админку
- XSS через markdown, `title`, `excerpt`, `photo_author`
- Утечка `SUPABASE_SERVICE_ROLE_KEY` или ключей Edge Functions
- Несанкционированная публикация / удаление новостей
- SSRF через `source_url` или загрузку изображений
- Подмена `?article=` / `?video=` для доступа к неопубликованному

## Что НЕ считается уязвимостью

- Публичный `SUPABASE_ANON_KEY` (норма для Supabase)
- Отсутствие CSP (GitHub Pages не позволяет гибко настроить заголовки)
- Отсутствие rate limiting на поиск (клиентский debounce)
- Ошибки в сторонних CDN (`jsdelivr`, `fonts.googleapis.com`)
- 404 на `/favicon.ico` (есть `link rel="icon"`)

## Меры защиты

### Supabase RLS

- **`news`**:
  - `select` — только `status = 'published'` и `deleted_at is null` для `anon`;
  - `insert/update/delete` — только `authenticated` с ролью `admin`.
- **`videos`**:
  - `select` — всем;
  - `insert/update/delete` — только `admin`.
- **`app_settings`**:
  - `select` — `authenticated`;
  - `update` — только `admin`.
- **`admins`**:
  - `select` — только `authenticated`;
  - `insert/update/delete` — только `service_role`.

### Админка

- Вход: email + пароль → проверка `admins` → 2FA (Supabase MFA, AAL2).
- `admin/auth.js` проверяет сессию и AAL2 на каждой странице.
- Редирект на `index.html`, если 2FA не пройден.

### Edge Functions

- **`publish-news`** — требует `apikey` и `Authorization: Bearer <anon>`; внутри проверяет, что новость `published`.
- **`publish-scheduled`** — вызывается по cron с `apikey` (не `Authorization`).

### Клиент

- `DOMPurify` с `ADD_ATTR:['target','allowfullscreen','frameborder','referrerpolicy']`.
- `isValidYT` / `isValidNum` — валидация перед вставкой в DOM/URL.
- `escapeHtml` — для всех пользовательских строк.
- `referrer` = `strict-origin-when-cross-origin`.
- `go()` принимает только относительные URL (`./`, `?article=`, `?video=`).

## Известные ограничения

- CSP не задан (GitHub Pages не позволяет гибко настроить заголовки).
- `SUPABASE_ANON_KEY` виден в исходниках — это ожидаемо.
- Service Worker кэширует только оболочку (`./`, `style.css`, `file/main.png`).
- `feed.xml` — шаблон, наполняется вручную или через GitHub Action.

## Обновления безопасности

Критические исправления выпускаются как patch-версии (`2.0.x`) и описываются в `CHANGELOG.md` в разделе «Исправлено».

## Контакты

- Telegram: [@Metro_New_Official](https://t.me/Metro_New_Official)
- Email: **metro.new.help@gmail.com**
- Discord: https://discord.com/invite/WjGZBs3HMX
