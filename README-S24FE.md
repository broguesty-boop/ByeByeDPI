# DPI Bypass KZ — отдельная сборка для Samsung Galaxy S24 FE

Релиз: [v2.0.0-kz-s24fe](https://github.com/broguesty-boop/ByeByeDPI/releases/tag/v2.0.0-kz-s24fe).


Package: `io.github.broguesty.byebyedpi.s24fe`  
Название в лаунчере: **DPI Bypass KZ**  
Версия: `2.0.0-kz-s24fe` (versionCode 2001)  
Подпись: тот же ключ KZ-сборки (`CN=DPI Bypass Build, O=broguesty-boop, C=KZ`)

## Зачем отдельный package

Если на телефоне уже стояла другая сборка ByeByeDPI / DPI Bypass KZ с другим
package ID или подписью, Android при установке пишет **«Приложение не установлено»**.
Этот APK ставится **рядом** с существующей сборкой, не заменяя её и не удаляя
её настройки. Настройки и выбранные стратегии у side-by-side копии свои.

Если же вы ставите этот APK на чистый телефон или поверх сборки с тем же package
`io.github.broguesty.byebyedpi.s24fe` и той же подписью — установка обычная.

## Samsung S24 FE (One UI) — если пишет «Приложение не установлено»

1. **Auto Blocker**: Настройки → Безопасность и конфиденциальность →
   Автоблокировщик → выключить блокировку установки из неизвестных источников.
2. Разрешите установку неизвестных приложений для того приложения, через которое
   открываете APK: Настройки → Приложения → Мои файлы (или Chrome) → Установка
   неизвестных приложений → разрешить.
3. Отключите на время установки Google Play Protect (Play Маркет → профиль →
   Play Защита → шестерёнка → выключить сканирование).
4. Не ставьте APK из «Безопасной папки» (Secure Folder) — копируйте в обычную
   память и открывайте оттуда.

## Что внутри

- Локальный обход DPI без root и без внешнего сервера (ByeByeDPI 1.8.3).
- KZ-список доменов для подбора стратегий.
- Нативные библиотеки `libbyedpi.so` и `libhev-socks5-tunnel.so` из официального
  релиза ByeByeDPI 1.8.3.
- `DPI-Bypass-KZ-2.0.0-kz-s24fe-arm64-v8a.apk` — для S24 FE (Exynos 2400e) и
  других arm64-телефонов, меньше размером.
- `DPI-Bypass-KZ-2.0.0-kz-s24fe-universal.apk` — все ABI (arm64-v8a, armeabi-v7a,
  x86, x86_64).

## Установка и запуск

1. Скачайте APK.
2. Установите; при запросе разрешите установку из неизвестных источников.
3. Откройте **DPI Bypass KZ** → **Подключить** → разрешите VPN.
4. Настройте списки доменов и подбор стратегий как в основной KZ-сборке:
   README-KZ и релиз `v2.0.0-kz`.

SHA-256 указан в файле `DPI-Bypass-KZ-2.0.0-kz-s24fe-arm64-v8a.apk.sha256`.

## Лицензия

GPL-3.0. Оригинал: [romanvht/ByeByeDPI](https://github.com/romanvht/ByeByeDPI),
[broguesty-boop/ByeByeDPI](https://github.com/broguesty-boop/ByeByeDPI).
