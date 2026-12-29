[← Kyty Launcher](README.md) · [GPU reports / Отчёты](COMPATIBILITY.md)

# FAQ

## English

**Where is the game?**  
Use your own legally obtained copy. The package contains the launcher and emulator. For the reference configuration use PPSA03541 01.031.000.

**Why does the log mention 4K when I selected 1080p?**  
The scene, upscaler input, game output surfaces and window may have different sizes. A 3840×2160 VideoOut line alone cannot tell you the rendering resolution.

**What does exit code 321 mean?**  
Several failures share this exit code. Include the first error, source file and line, GPU, driver and ZIP report. A missing Vulkan feature, a device loss and a host exception need separate diagnoses.

**What should I try for slow motion or flickering?**  
Keep VBlank at 60 and frame generation off. Run the same fight for 2–3 minutes with diagnostics. Record the game clock mode and stopwatch result. Change one option per run. For flicker, note whether it happens after a replay, round change or pause.

**Can I move the emulator, reuse a friend's shader cache or remap keys?**  
Keep both folders together and let the cache warm up locally. Driver-specific data may be rejected on a different PC. Keyboard bindings are in Settings → Controls.

**What do I send?**  
Send the diagnostics ZIP privately with launcher and package version, game version, CPU, GPU, driver, RAM, settings, arena and the moment of failure. Leave out game files, account data and keys.

## Русский

**Где игра?**  
Используйте собственную легально приобретённую копию. В комплекте лаунчер и эмулятор. Основная проверенная версия — PPSA03541 01.031.000.

**Почему в логе есть 4K, если выбрано 1080p?**  
Размеры сцены, входа апскейлера, игровых буферов и окна могут различаться. По одной строке VideoOut 3840×2160 нельзя определить разрешение рендера сцены.

**Что означает код 321?**  
Этот код встречается при разных сбоях. Нужны первая ошибка, файл и строка, видеокарта, драйвер и ZIP-отчёт. Отсутствие функции Vulkan, потеря устройства и исключение на стороне ПК разбираются по-разному.

**Как проверить замедление или мерцание?**  
Оставьте VBlank 60 и выключите генерацию кадров. Проведите 2–3 минуты одного и того же боя с диагностикой. Укажите режим таймера и результат замера секундомером. Между прогонами меняйте одну опцию. При мерцании отметьте связь с повтором, сменой раунда или паузой.

**Можно перенести эмулятор, взять чужой кэш или переназначить клавиши?**  
Держите обе папки рядом. Дайте кэшу прогреться на своём ПК. Часть данных зависит от видеокарты и драйвера. Назначения клавиш доступны в разделе «Настройки → Управление».

**Что отправить?**  
В личные сообщения пришлите ZIP диагностики, версии лаунчера, пакета и игры, процессор, видеокарту, драйвер, ОЗУ, настройки, арену и момент сбоя. Не прикладывайте файлы игры, данные учётной записи или ключи.
