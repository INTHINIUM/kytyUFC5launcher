[← Kyty Launcher](README.md) · [FAQ](FAQ.md)

# GPU reports / Отчёты по видеокартам

**Tested / Проверено** — a fight ran on this configuration / на этой конфигурации прошёл бой.  
**Experimental / Экспериментально** — partial success or a reported fault / есть ограничения или сбои.  
**Untested / Не проверено** — insufficient evidence / недостаточно данных.

Historical results apply to the stated builds only. “?” means the tester did not confirm that detail. Two 3060 reports are separate.  
Результаты относятся к указанным версиям. Знак «?» означает отсутствие подтверждения. Два отчёта по 3060 относятся к разным тестам.

| GPU · VRAM | CPU · RAM | Build · game / Сборка · игра | Status / Статус | Observations / Наблюдения |
|---|---|---|---|---|
| RTX 5070 Laptop · 8 GB | i7-13650HX · 24 GB | #30 · 01.031.000 | Tested / Проверено | FSR & DLSS Performance, 1080p output, VBlank 60, FG off, scene scaling, crowd off, pace on. Fights ran / Бои запускались. |
| GTX 1070 · 8 GB · driver 582.66 | ? · ? | #26 · 01.031.000 | Experimental / Экспериментально | Repeated Vulkan device loss in combat / Повторный сбой Vulkan в бою. |
| GTX 1070 · 8 GB | ? · ? | #26 · 01.032.000 | Experimental / Экспериментально | Device loss on entering a fight / Сбой при входе в бой. |
| RTX 3060 Laptop · 6 GB | Ryzen 7 5800H · 16 GB | ? · ? | Experimental / Экспериментально | DLSS Ultra Performance. Slow motion, flicker and a crash / Замедление, мерцание и вылет. |
| RTX 3060 Laptop · 6 GB | ? · ? | ? · 01.032.000 | Experimental / Экспериментально | FSR Performance, SDK 640×360 → 1280×720. Linear fallback in 324/3000 events / Линейное масштабирование в 324 из 3000 событий. |
| RTX 4070 Mobile · 8 GB | i7-13700H · 32 GB | ? · ? | Experimental / Экспериментально | Slow motion reported, timing data missing / Жалоба на замедление без замеров темпа. |
| RTX 2060, RX 6600, RX 6700 XT, RX 7800 XT | — | — | Untested / Не проверено | No matched reports in this dataset / В этой выборке нет подтверждения. |

## Known issues / Известные проблемы

- **GTX 1070** — the last GPU checkpoint does not identify a faulty shader. Include the raw log and driver version. / Последняя метка GPU не доказывает вину шейдера. Приложите исходный лог и версию драйвера.
- **Replays / Повторы** — report flicker separately from performance. Include the round and upscaler. / При мерцании укажите раунд и апскейлер отдельно от жалобы на FPS.
- **Timing / Темп** — a smooth frame rate can coexist with slow gameplay. Measure 10 seconds on the fight clock against a stopwatch. / Даже при плавной картинке бой может замедляться. Сравните 10 секунд таймера боя с секундомером.
- **Memory / Память** — scene changes can cause spikes. VRAM capacity alone cannot predict a crash. / При смене сцены возможны пики. По одному объёму VRAM причину вылета определить нельзя.
