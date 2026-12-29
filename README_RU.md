# Авиа-краш-песочница — Android APK

Это подготовленный Capacitor-проект на основе исходного HTML. Сам HTML игры находится в `www/index.html` и не переписывался.

## Самый простой путь: собрать APK в облаке GitHub Actions

Понадобится аккаунт GitHub. Android Studio на телефоне не нужна: сборка выполняется на серверах GitHub.

1. Скачай ZIP проекта и распакуй его.
2. На GitHub создай **новый приватный репозиторий**.
3. Загрузи в репозиторий всё содержимое распакованной папки (включая скрытую папку `.github`). Важно: `package.json`, `capacitor.config.json`, `README_RU.md`, папки `www` и `.github` должны лежать в корне репозитория.
4. Открой вкладку **Actions** репозитория. Если GitHub попросит разрешить запуск Actions, подтверди.
5. Выбери workflow **Build Android APK** и нажми **Run workflow**. Если workflow не появился, проверь, что файл `.github/workflows/build-apk.yml` загружен в репозиторий.
6. Дождись зелёной галочки у сборки. Открой завершённый запуск и внизу найди **Artifacts**.
7. Скачай `flight-crash-sandbox-debug-apk.zip`, распакуй его и получишь `app-debug.apk`.
8. Перенеси APK на Android-телефон и открой его для установки. Android может попросить разрешить установку из того приложения, которым ты открыл APK. Разрешай это только для файла, который собрал ты сам.

## Если собираешь на компьютере

Нужны Node.js 22, Java 21, Android Studio и Android SDK.

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

В Android Studio дождись Gradle Sync, затем выбери **Build → Build Bundle(s) / APK(s) → Build APK(s)**. APK обычно появится в `android/app/build/outputs/apk/debug/app-debug.apk`.

## Важно о работе игры

- Исходный HTML использует Three.js с CDN `cdnjs.cloudflare.com` и шрифт Google Fonts. Поэтому при первом запуске и для загрузки этих ресурсов нужен интернет. Если CDN недоступен, 3D-сцена может не загрузиться.
- Файл игры скопирован без изменения игровой логики. Этот проект упаковывает HTML в Android-приложение, но не является проверкой всех игровых функций на каждом телефоне.
- Производительность 3D-графики зависит от модели телефона и браузерного компонента Android System WebView.
- Это **debug APK** для личной установки и тестирования, не подписанный release APK для публикации в Google Play.
