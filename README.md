# MyAmongusApps

Каталог приложений для магазина внутри **Amongus Phone Manager**.

## Структура

- `catalog.json` — список приложений магазина.
- `categories.json` — категории для фильтрации.
- `icons/` — иконки приложений (PNG, предпочтительно квадратные 512×512).

## Как добавить приложение

Добавьте объект в массив `apps` файла `catalog.json`:

```json
{
  "id": "example-app",
  "name": "Example App",
  "description": "Краткое описание приложения",
  "icon": "icons/example-app.png",
  "category": "tools",
  "github_repo": "OWNER/REPOSITORY",
  "asset_pattern": "*.apk",
  "architecture": ["arm64-v8a", "universal"],
  "version": null,
  "sha256": null
}
```

### Поля

- `id` — уникальный стабильный идентификатор, латиница, цифры и дефисы.
- `name` — название приложения.
- `description` — описание для пользователя.
- `icon` — путь к иконке в этом репозитории; можно указать `null`.
- `category` — ID категории из `categories.json`.
- `github_repo` — GitHub-репозиторий, из Releases которого магазин ищет APK (`OWNER/REPOSITORY`).
- `asset_pattern` — необязательный glob-шаблон имени APK-файла в последнем опубликованном Release. По умолчанию `*.apk`.
- `architecture` — необязательные поддерживаемые варианты ABI, например `arm64-v8a`, `armeabi-v7a`, `universal`.
- `version` — необязательная подсказка о версии; фактическая версия может определяться по Release.
- `sha256` — необязательный SHA-256 APK для проверки целостности.

## Источник каталога

Публичный raw URL каталога:

`https://raw.githubusercontent.com/sergey787232/MyAmongusApps/main/catalog.json`

Категории:

`https://raw.githubusercontent.com/sergey787232/MyAmongusApps/main/categories.json`

Магазин должен читать только этот каталог, а APK получать из указанных в нём GitHub Releases. Не добавляйте приложения, которым вы не доверяете. Для приватных репозиториев потребуется отдельная авторизация в самом приложении.

## Обновление каталога

После изменения JSON сохраните валидный JSON и отправьте commit в ветку `main`. Магазин сможет перечитать каталог при обновлении.
