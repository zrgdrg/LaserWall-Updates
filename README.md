# LaserWall для Android

[Скачать APK и посмотреть историю версий](https://github.com/zrgdrg/LaserWall-Updates/releases)

В каждом APK есть приложение и совместимая прошивка LaserWall. Файл с пометкой **Pre-release** предназначен для тестировщиков. Если стабильных выпусков ещё нет, дождитесь первого релиза без этой пометки перед установкой на рабочие системы.

## Первая установка или переход со старой версии

1. Откройте страницу выпуска на телефоне. В разделе **Assets** выберите файл с расширением **.apk**.
2. Откройте скачанный файл и подтвердите установку в Android. Если потребуется, разрешите установку приложений из используемого браузера.
3. **С b168 переходите сразу на [b175](https://github.com/zrgdrg/LaserWall-Updates/releases/tag/v2.4-b175)**. У этих сборок совместимые подписи. Установка b175 поверх b168 проверена на эмуляторе Android.
4. **У b174 другая подпись.** Android не установит b175 поверх b174. Если вы пользуетесь b174, не удаляйте приложение без сохранения настроек. При конфликте подписи обратитесь к поставщику.

## Следующие обновления

Начиная с 2.4 приложение при открытии проверяет доступность новой версии через GitHub. По умолчанию оно предлагает только стабильные выпуски. Для ручной проверки откройте **Настройки → Обновления приложения → Проверить обновления**. Тестировщики могут включить **Получать тестовые версии**. Тестовые файлы доступны всем.

Для проверки нужен интернет. Приложение не переключает Wi-Fi. Установка APK и обновление прошивки контроллеров запускаются отдельно. Для передачи прошивки по Wi-Fi подключите телефон к сети с прямым доступом к контроллеру. Через мост доступны команды управления, но загрузка прошивки через него не поддерживается.

## Проверка файла

Сравните SHA-256 скачанного APK с файлом SHA256SUMS.txt из того же выпуска. Установщик Android проверяет подпись приложения при обновлении.

Идентификатор приложения `com.laserwall.controller`. Отпечатки SHA-256 сертификатов зависят от версии APK:

- **b174 (отдельный ключ):** `197185039E6EA2DE90D8E617DDD68D001950BF7098F2C83E73E64B59BAB83E14`
- **b168 и b175 (основной ключ, Android 9 и новее):** `3AA75B902A2AD12FC36ABE2568A1CEF1BBEBA30B0574D9A167CCD5F9B17905A4`

В b168 и b175 на Android 8 используется отдельный прежний сертификат совместимости. Это не относится к b174, который подписан новым ключом (схемы APK Signature Scheme v2 и v3). Проверить сертификат можно командой `apksigner verify --verbose --print-certs <APK>`. Сверяйте отпечаток именно для установленной или скачанной версии. Архивы Source code содержат только материалы со страницы загрузок.

---

## LaserWall for Android

[Download APK and read release notes](https://github.com/zrgdrg/LaserWall-Updates/releases). Choose the **.apk** under Assets. **Pre-release** builds are intended for testing. **From b168, update directly to b175.** Build b174 has a different signing certificate. Android cannot install b175 over b174. Keep your existing installation and contact your supplier before removing an app with local settings.

From version 2.4, open **Settings** to check for updates or opt into test builds. App installation requires confirmation. The bundled controller firmware is installed separately. Wi-Fi firmware transfer requires direct connectivity to each controller.
