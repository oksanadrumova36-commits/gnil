# Проволка (ProvolkaSim 11) — проект для iOS

Обновлённая версия игры, извлечённая из `ProvolkaSim_11 (1).apk`.
Игра целиком — один HTML-файл: `www/index.html` (~25,9 МБ, ресурсы встроены внутрь).
Android-оболочка (Java/Kotlin, classes.dex) для iOS не нужна и не включена.
Файлы `config.json` и `runtime.cache` из APK относятся к оболочке HtmlToApk — игре не нужны.

## Важно
- Собрать .ipa можно только на macOS с Xcode (или на macOS-сервере). В Windows/Linux это невозможно.
- Для установки на iPhone нужна подпись: бесплатный Apple ID (7 дней) или платный аккаунт разработчика.
- Мультиплеер (PeerJS) грузится из интернета — на iPhone нужен интернет.
- Workflow использует `macos-15` (образ `macos-14` удалён GitHub 02.11.2026) и собирает
  `-workspace App.xcworkspace`, чтобы подключить фреймворк Capacitor из CocoaPods.

## Способ 1. Есть Mac
1. Установите Node.js и Xcode.
2. В папке проекта:
       npm install
       npx cap add ios
       npx cap sync ios
       npx cap open ios
3. В Xcode: target App → Signing & Capabilities → выберите свой Team.
4. В Info.plist оставьте только Landscape-ориентации.
5. Подключите iPhone → Run (▶). Для .ipa: Product → Archive → Distribute App.

## Способ 2. Нет Mac — GitHub Actions
1. Создайте репозиторий на GitHub и загрузите туда всё содержимое этой папки
   (файл index.html ~26 МБ — это нормально, лимит 100 МБ).
2. Вкладка Actions → "Build unsigned IPA" → Run workflow.
3. Скачайте артефакт ProvolkaSim.ipa (без подписи).
4. Подпишите и поставьте на iPhone через Sideloadly или AltStore (бесплатный Apple ID, 7 дней).

## Способ 3. Без сборки вообще
Выложите www/index.html на любой HTTPS-хостинг, откройте в Safari на iPhone →
«Поделиться» → «На экран Домой». Игра запустится как приложение.
