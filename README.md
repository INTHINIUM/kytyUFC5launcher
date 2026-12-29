![Kyty Launcher](assets/kyty-octagon.png)

# Kyty Launcher

[English](#english) · [Русский](#русский) · [FAQ](FAQ.md) · [GPU tests / Тесты видеокарт](COMPATIBILITY.md)

## English

Community beta for running your own copy of **UFC 5** on Windows with the Kyty emulator. With support from the **Dynasty Team** Discord community. This independent project is unaffiliated with EA, UFC and Sony. No game files, firmware or keys are included.

[Download the public release](https://github.com/INTHINIUM/kytyUFC5launcher/releases/latest) · [Dynasty Team Discord](https://discord.gg/hjfYAe2GW9)

### First fight

1. Extract the entire ZIP into a writable folder. Keep `Launcher` and `kytyemulator` together.
2. Open `Launcher/KytyLauncher.exe`, choose your game folder and check the version. The reference build is **PPSA03541 01.031.000**. Some options can be skipped on 01.032.000.
3. Start with **FSR 3.1 Performance**, 1080p output, VBlank 60, frame generation off and shader precompilation on. Keep experimental options off for a baseline. Try DLSS on compatible RTX hardware.
4. To update, use the launcher and keep both components at the same release. If verification fails, extract a fresh full release into a new folder. Keep the old folder until you verify your saves.

### What has been tested

Use 64-bit Windows, the .NET 8 Desktop Runtime x64 and a Vulkan driver compatible with your GPU. The reference PC ran fights with an **i7-13650HX, RTX 5070 Laptop 8 GB and 24 GB RAM**. Minimum specifications and a guaranteed frame rate have yet to be established. Check [hardware reports and known issues](COMPATIBILITY.md) before downloading.

### Help us reproduce a problem

Use **Settings → System → Launch with diagnostics**. Note the time and what happened, especially after a pause, during a strike or in a replay. Check the report for personal paths before sharing it privately. See [how to report a bug](FAQ.md#english).

---

## Русский

Бета-версия лаунчера и эмулятора Kyty для запуска собственной копии **UFC 5** на Windows. При поддержке Discord-сообщества **Dynasty Team**. Независимый проект без официальной связи с EA, UFC и Sony. Игра, прошивки и ключи в комплект не входят.

[Скачать публичную версию](https://github.com/INTHINIUM/kytyUFC5launcher/releases/latest) · [Discord Dynasty Team](https://discord.gg/hjfYAe2GW9)

### Первый бой

1. Распакуйте весь ZIP в папку с правом записи. Оставьте папки `Launcher` и `kytyemulator` рядом.
2. Запустите `Launcher/KytyLauncher.exe`, выберите папку игры и проверьте версию. Основные тесты проводились на **PPSA03541 01.031.000**. На 01.032.000 часть опций может пропускаться.
3. Для первого сравнения выберите **FSR 3.1 Скорость**, вывод 1080p и VBlank 60. Включите предкомпиляцию шейдеров, отключите генерацию кадров и экспериментальные опции. На совместимых RTX можно попробовать DLSS.
4. Обновляйте комплект через лаунчер. При ошибке проверки распакуйте полный архив в новую папку. Сохраните старую папку до проверки сохранений.

### На чём проверяли

Для запуска нужны 64-разрядная Windows, .NET 8 Desktop Runtime x64 и совместимый драйвер Vulkan. На ПК с **i7-13650HX, RTX 5070 Laptop 8 ГБ и 24 ГБ ОЗУ** удалось провести бои. Подтверждённого минимума и гарантированного FPS пока нет. Перед загрузкой посмотрите [отчёты и известные проблемы](COMPATIBILITY.md).

### Как помочь с ошибкой

Выберите **Настройки → Система → Запуск с диагностикой**. Запишите время и событие, например выход из паузы, удар или повтор. Перед отправкой в личные сообщения проверьте отчёт на наличие личных путей. [Что приложить к отчёту](FAQ.md#русский).
