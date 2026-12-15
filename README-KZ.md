# DPI Bypass KZ

Сборка [ByeByeDPI](https://github.com/romanvht/ByeByeDPI) для Android: локальный обход DPI без root и без внешнего сервера.

Приложение поднимает локальный VPN-интерфейс, перехватывает TCP-соединения и применяет к TLS ClientHello приёмы фрагментации/десинхронизации. Трафик не уходит на сторонние серверы, IP-адрес не скрывается и не шифруется.

## Установка

1. Скачайте APK из раздела **Releases**.
2. Разрешите установку из неизвестных источников.
3. Откройте приложение и нажмите **Подключить**. Android покажет запрос на создание VPN-подключения — разрешите.

Пакет: `io.github.broguesty.byebyedpi`  
Версия: `2.0.0-kz` (на основе ByeByeDPI 1.8.3)

## Быстрый старт

1. Нажмите **Подключить**.
2. Откройте заблокированный сайт. Если он не грузится — переходите к подбору стратегии.
3. **Подбор стратегий** → шестерёнка → **Списки доменов для проверки** → выберите **kz**.
4. **Начать проверку**. Приложение переберёт встроенные стратегии и покажет результат по каждому домену.
5. Нажмите на лучшую стратегию → **Применить и запустить**.

Список `kz` добавлен в эту сборку: `facebook.com`, `instagram.com`, `t.me`, `x.com`, `youtube.com`, `meduza.io`, `svoboda.org`, `azattyq.org`, `rferl.org`, `novayagazeta.eu`, `zona.media`, `kloop.kg`, `huggingface.co`, `chatgpt.com`, `gemini.google.com`, `reddit.com`, `soundcloud.com`, `linkedin.com`.

## Стратегии, с которых стоит начать

```
-s1 -d3+s -a1 -At,r,s,c -r1+s -a1
```

```
-f-1 -t8 -n {sni} -a1
```

```
-d1 -q2 -a1 -At,r,s,c -s5 -o1+s -d3+s -s6+s -d9+s -s12+s -d15+s -s20+s -s25+s -s30+s -s35+s -a1
```

```
-o1 -a1 -At,r,s,c -f-1 -a1 -At,r,s,c -d1+sm -a1 -At,r,s,c -n {sni} -Qr -f1 -d1+sm -s2+sm -S -a1
```

Для YouTube и Google обычно лучше работают стратегии с `-Qr`, `-f-1`, `-s1` и `-d1`. Для Telegram — с `-d1`, `-q2`, `-s5`. Точный набор зависит от оператора и региона, поэтому встроенный тест важнее готовых рецептов.

## Если не работает

- **Сайт не открывается ни с одной стратегией.** DPI может блокировать по IP-адресу, а не по SNI. ByeDPI в таком случае не поможет — нужен VPN или прокси.
- **Работает в браузере, но не в приложении.** Некоторые приложения используют QUIC/UDP или собственный TLS. Отключите QUIC в браузере (Chrome: `chrome://flags/#enable-quic` → Disabled) или добавьте приложение в исключения VPN.
- **Приложение вылетает во время теста.** В настройках подбора увеличьте «Ожидание между проверками» до 2–6 секунд.
- **После перезагрузки VPN не поднялся.** Включите «Автозапуск приложения при включении устройства» и «Автоматическое подключение», отключите оптимизацию батареи для приложения.
- **На Android TV пультом неудобно.** Подключите USB-мышь или используйте приложение-пульт с тачпадом.

## Ограничения

- Не скрывает IP и не шифрует трафик — это не VPN для анонимности.
- Не обходит блокировки на уровне IP, DNS-подмену и полный white-list оператора.
- Не помогает, если провайдер блокирует сам протокол или требует авторизацию в captive portal.
- В некоторых странах обход блокировок регулируется законом; ответственность за использование лежит на пользователе.

## Сборка

```bash
git clone --recursive https://github.com/broguesty-boop/ByeByeDPI.git
cd ByeByeDPI
export JAVA_HOME=/path/to/jdk17
export ANDROID_HOME=/path/to/android-sdk
export BYEBYEDPI_STORE_FILE=/path/to/release.jks
export BYEBYEDPI_STORE_PASSWORD=...
export BYEBYEDPI_KEY_ALIAS=...
export BYEBYEDPI_KEY_PASSWORD=...
./gradlew assembleRelease
```

APK: `app/build/outputs/apk/release/`.

Готовые нативные библиотеки `libbyedpi.so` и `libhev-socks5-tunnel.so` взяты из официального релиза ByeByeDPI 1.8.3 и лежат в `app/src/main/jniLibs/`. Поэтому для сборки не нужен NDK.

## Лицензия

GPL-3.0. Оригинал: [romanvht/ByeByeDPI](https://github.com/romanvht/ByeByeDPI).  
ByeDPI: [hufrea/byedpi](https://github.com/hufrea/byedpi).  
hev-socks5-tunnel: [heiher/hev-socks5-tunnel](https://github.com/heiher/hev-socks5-tunnel).
