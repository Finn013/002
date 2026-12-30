# STATUS — 002 «Оффлайн Конвертер Валют» (PWA + Android APK через Capacitor)

> Handoff-памятка для AI-агентов и разработчиков. Проверено по коду на 2026-12-30.
> Статус: **эксперимент (июнь–июль 2025)**; главная ценность — отработанный рецепт сборки APK из PWA через GitHub Actions.

## Назначение
Офлайн-конвертер валют с **ручными курсами**: пользователь сам добавляет валюты и их курс к базовой, ведёт историю конвертаций; светлая/тёмная тема. Сетевых запросов к API курсов нет.

## Стек
Ванильный HTML/CSS/JS (один файл), `localStorage` (ключи `currencies`, `baseCurrency`, `history`, `theme`). Обёртка Android — Capacitor (`com.finn013.app002`), сборка в GitHub Actions (JDK 21, Node 20).

## Карта файлов
- `www/index.html` — **рабочая копия приложения** (её берёт Capacitor, `webDir: www`).
- `013.html` (корень) — байт-в-байт копия `www/index.html` (дубль для GitHub Pages).
- `www/sw.js`, `www/manifest.json`, `sw.js` — PWA.
- `capacitor.config.json`, `package.json` — Capacitor.
- `android/` — сгенерированный Android-проект (обязателен в репо для CI).
- `.github/workflows/build.yml` — сборка **release** APK (артефакт `app-release.apk`).
- `СБОРКА_APK_ИТОГИ.md` — подробный разбор ошибок CI и рабочие конфиги (читать первым при проблемах сборки).
- `www/git_push.sh` — локальный скрипт add/commit/push.

## Как запустить
- Веб: открыть `www/index.html` или https://finn013.github.io/002/013.html (Pages настроен, живость не проверялась).
- APK: push в `main` → Actions → артефакт. Локально: `npm install && npx cap sync android && cd android && ./gradlew assembleRelease`.

## Что сделано
Конвертация, управление списком валют, история, тема, адаптив; CI-сборка APK.

## Не доделано / проблемы
- `package.json` содержит **дублирующиеся ключи** зависимостей Capacitor (`^5.2.2` и `^7.4.2`); фактически применяется последний (7.x). Почистить.
- Workflow передаёт подпись через секреты (`KEYSTORE_BASE64`, `KEY_ALIAS`, `KEY_PASSWORD`, `KEYSTORE_PASSWORD`), но `android/app/build.gradle` их **не читает** — там жёстко прописана своя конфигурация подписи. Нужно перевести `signingConfigs` на `System.getenv(...)`.
- ⚠️ Секреты подписи закоммичены (keystore-файл в `android/app/` и пароли в `build.gradle`). Не копировать их никуда; ключ считать скомпрометированным, перевыпустить и убрать из истории.
- Дубли `013.html`/`www/index.html` и `sw.js`/`www/sw.js` — править оба или оставить один источник.
- Курсы только ручные.

## Связанные репозитории
Самостоятелен. Рецепт Capacitor-сборки пригоден для других PWA пользователя (Android-линейка).

## Подводные камни
- Git на Windows не сохраняет +x у `gradlew` — в CI есть `chmod +x`.
- Папки `android/` и `www/` не добавлять в `.gitignore` (ломает CI).
