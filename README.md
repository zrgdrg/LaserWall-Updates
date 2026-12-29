# LaserWall для Android

[Скачать APK и посмотреть историю версий](https://github.com/zrgdrg/LaserWall-Updates/releases)

В каждом APK есть приложение и совместимая прошивка LaserWall. Файл с пометкой **Pre-release** предназначен для тестировщиков. Если стабильных выпусков ещё нет, дождитесь первого релиза без этой пометки перед установкой на рабочие системы.

## Первая установка или переход со старой версии

1. Откройте страницу выпуска на телефоне. В разделе **Assets** выберите файл с расширением **.apk**.
2. Откройте скачанный файл и подтвердите установку в Android. Если потребуется, разрешите установку приложений из используемого браузера.
3. **Переход с b168 или более ранней версии со старой подписью на b174:** ключ подписи изменился. Android не сможет установить новый APK поверх старого приложения. Сначала сохраните необходимые настройки и данные, затем удалите прежнее приложение и установите b174 вручную. Удаление приложения может привести к потере локальных настроек.
4. После перехода на b174 последующие версии с тем же новым ключом смогут устанавливаться как обычные обновления. При неожиданном конфликте подписи не удаляйте приложение до проверки сертификата и обращения к поставщику.

## Следующие обновления

Начиная с 2.4 приложение при открытии проверяет доступность новой версии через GitHub. По умолчанию оно предлагает только стабильные выпуски. Для ручной проверки откройте **Настройки → Обновления приложения → Проверить обновления**. Тестировщики могут включить **Получать тестовые версии**. Тестовые файлы доступны всем.

Для проверки нужен интернет. Приложение не переключает Wi-Fi. Установка APK и обновление прошивки контроллеров запускаются отдельно. Для передачи прошивки по Wi-Fi подключите телефон к сети с прямым доступом к контроллеру. Через мост доступны команды управления, но загрузка прошивки через него не поддерживается.

## Проверка файла

Сравните SHA-256 скачанного APK с файлом SHA256SUMS.txt из того же выпуска. Установщик Android проверяет подпись приложения при обновлении.

Идентификатор приложения `com.laserwall.controller`. Отпечатки SHA-256 сертификатов зависят от версии APK:

- **b174 (новый постоянный ключ):** `197185039E6EA2DE90D8E617DDD68D001950BF7098F2C83E73E64B59BAB83E14`
- **b168 (исторический ключ, Android 9 и новее):** `3AA75B902A2AD12FC36ABE2568A1CEF1BBEBA30B0574D9A167CCD5F9B17905A4`

В b168 на Android 8 использовался отдельный прежний сертификат совместимости. Это не относится к b174, который подписан новым ключом (схемы APK Signature Scheme v2 и v3). Проверить сертификат можно командой `apksigner verify --verbose --print-certs <APK>`. Сверяйте отпечаток именно для установленной или скачанной версии. Архивы Source code содержат только материалы со страницы загрузок.

---

## LaserWall for Android

[Download APK and read release notes](https://github.com/zrgdrg/LaserWall-Updates/releases). Choose the **.apk** under Assets. **Pre-release** builds are intended for testing. **Migrating from b168 (or earlier old-signed builds) to b174:** the signing key has changed. Back up your settings and data, uninstall the old app, and install b174 manually. Uninstalling may erase local settings. Updates signed with the same new key can then be installed normally. For any unexpected signature conflict, keep the installed app and contact your supplier.

From version 2.4, open **Settings** to check for updates or opt into test builds. App installation requires confirmation. The bundled controller firmware is installed separately. Wi-Fi firmware transfer requires direct connectivity to each controller.
