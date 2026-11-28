# Doza: релизы для Android

Doza: трекер приёма лекарств, витаминов и добавок. Напоминания, расписания, статистика, виджеты. Работает офлайн.

Сайт: https://doz.hubcore.org

Здесь только готовые APK. Исходников в этом репозитории нет.

## Установка

1. Открой [последний релиз](../../releases/latest) на телефоне и скачай `doza-<версия>.apk`.
2. Открой файл. Android попросит разрешить установку из неизвестных источников для браузера или файлового менеджера: разреши.
3. Нажми «Установить».

Внимание: APK ставится вне Google Play, режим «Неизвестные источники» снижает защиту телефона. Скачивай файл только из этого репозитория или с https://doz.hubcore.org. После установки разрешение можно отозвать в настройках.

## Проверка SHA-256

В релизе есть файл `doza-<версия>.apk.sha256` и хеш в описании. Сверь его с хешем скачанного файла.

- Windows (PowerShell): `Get-FileHash doza-1.0.0.apk -Algorithm SHA256`
- Linux, macOS: `sha256sum doza-1.0.0.apk`
- Android (Termux): `sha256sum doza-1.0.0.apk`

Хеши должны совпасть. Если нет, не устанавливай файл.

## Обновления

Приложение само проверяет новые версии (можно выключить в «О приложении») и устанавливает их после проверки SHA-256. Обновления подписаны тем же ключом, что и первая установка.

## Поддержка

contact@hubcore.org

---

# Doza: Android releases

Doza is a medication, vitamin and supplement tracker for Android. Website: https://doz.hubcore.org

This repository only hosts release APKs, no source code.

## Install

1. Download `doza-<version>.apk` from the [latest release](../../releases/latest).
2. Open the file and allow installs from unknown sources for your browser or file manager when asked.
3. Tap Install.

Warning: this APK is installed outside Google Play. Enabling unknown sources lowers device protection; download only from this repository or https://doz.hubcore.org, and revoke the permission afterwards.

## Verify SHA-256

Compare the hash from the release notes or the `.sha256` file with your download: `Get-FileHash doza-1.0.0.apk -Algorithm SHA256` (PowerShell) or `sha256sum doza-1.0.0.apk` (Linux, macOS, Termux). If they differ, do not install.

## Updates

The app checks for new versions (can be turned off in About) and installs them after verifying SHA-256. Updates are signed with the same key as the first install.

Support: contact@hubcore.org
