# LaserWall для Android

[Скачать APK и посмотреть историю версий](https://github.com/zrgdrg/LaserWall-Updates/releases)

В каждом APK есть приложение и совместимая прошивка LaserWall. Файл с пометкой **Pre-release** предназначен для тестировщиков. Если стабильных выпусков ещё нет, дождитесь первого релиза без этой пометки перед установкой на рабочие системы.

## Первая установка или переход со старой версии

1. Откройте страницу выпуска на телефоне. В разделе **Assets** выберите файл с расширением **.apk**.
2. Откройте скачанный файл и подтвердите установку в Android. Если потребуется, разрешите установку приложений из используемого браузера.
3. При обновлении существующей установки проверьте, что Android предлагает обновить LaserWall. Если Android указывает на конфликт с уже установленным пакетом, сохраните старое приложение и обратитесь к поставщику. Удаление приложения может привести к потере настроек.

## Следующие обновления

Начиная с 2.4 приложение при открытии проверяет доступность новой версии через GitHub. По умолчанию оно предлагает только стабильные выпуски. Для ручной проверки откройте **Настройки → Обновления приложения → Проверить обновления**. Тестировщики могут включить **Получать тестовые версии**. Тестовые файлы доступны всем.

Для проверки нужен интернет. Приложение не переключает Wi-Fi. Установка APK и обновление прошивки контроллеров запускаются отдельно. Для передачи прошивки по Wi-Fi подключите телефон к сети с прямым доступом к контроллеру. Через мост доступны команды управления, но загрузка прошивки через него не поддерживается.

## Проверка файла

Сравните SHA-256 скачанного APK с файлом SHA256SUMS.txt из того же выпуска. Установщик Android проверяет подпись приложения при обновлении.

Идентификатор приложения `com.laserwall.controller`. Отпечаток SHA-256 сертификата LaserWall Android Release для Android 9 и новее

`3AA75B902A2AD12FC36ABE2568A1CEF1BBEBA30B0574D9A167CCD5F9B17905A4`

Android 8 использует прежний сертификат совместимости. Архивы Source code содержат только материалы со страницы загрузок.

---

## LaserWall for Android

[Download APK and read release notes](https://github.com/zrgdrg/LaserWall-Updates/releases). Choose the **.apk** under Assets. **Pre-release** builds are intended for testing. If Android refuses an update because of a signature conflict, keep the installed app to preserve settings and contact your supplier.

From version 2.4, open **Settings** to check for updates or opt into test builds. App installation requires confirmation. The bundled controller firmware is installed separately. Wi-Fi firmware transfer requires direct connectivity to each controller.
