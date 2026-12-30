# uHub для OpenWrt

[![Сборка пакетов](https://github.com/dcbeelinekz2/uhub-openwrt/actions/workflows/build-package.yml/badge.svg?branch=master)](https://github.com/dcbeelinekz2/uhub-openwrt/actions/workflows/build-package.yml)
[![Последний релиз](https://img.shields.io/github/v/release/dcbeelinekz2/uhub-openwrt)](https://github.com/dcbeelinekz2/uhub-openwrt/releases/latest)

Пакет [uHub](https://github.com/janvidar/uhub) — компактного ADC-хаба для роутеров и других устройств под OpenWrt. Рецепт собирает uHub **0.5.1** из зафиксированного исходного коммита и устанавливает сервер, утилиты, плагины, конфигурацию и init-службу OpenWrt.

## Скачать

Готовые `.ipk` доступны на странице [последнего релиза](https://github.com/dcbeelinekz2/uhub-openwrt/releases/latest). Выбирайте пакет под версию своей прошивки:

| OpenWrt | Цель сборки | Архитектура | OpenSSL | Пакет |
| --- | --- | --- | --- | --- |
| 21.02.7 | `ath79/tiny` | `mips_24kc` | 1.1 | [`uhub_0.5.1-2_openwrt-21.02.7_ath79-tiny_mips_24kc.ipk`](https://github.com/dcbeelinekz2/uhub-openwrt/releases/latest/download/uhub_0.5.1-2_openwrt-21.02.7_ath79-tiny_mips_24kc.ipk) |
| 22.03.7 | `ath79/tiny` | `mips_24kc` | 1.1 | [`uhub_0.5.1-2_openwrt-22.03.7_ath79-tiny_mips_24kc.ipk`](https://github.com/dcbeelinekz2/uhub-openwrt/releases/latest/download/uhub_0.5.1-2_openwrt-22.03.7_ath79-tiny_mips_24kc.ipk) |
| 23.05.5 | `ath79/tiny` | `mips_24kc` | 3 | [`uhub_0.5.1-2_openwrt-23.05.5_ath79-tiny_mips_24kc.ipk`](https://github.com/dcbeelinekz2/uhub-openwrt/releases/latest/download/uhub_0.5.1-2_openwrt-23.05.5_ath79-tiny_mips_24kc.ipk) |
| 24.10.5 | `ath79/tiny` | `mips_24kc` | 3 | [`uhub_0.5.1-r2_openwrt-24.10.5_ath79-tiny_mips_24kc.ipk`](https://github.com/dcbeelinekz2/uhub-openwrt/releases/latest/download/uhub_0.5.1-r2_openwrt-24.10.5_ath79-tiny_mips_24kc.ipk) |

Все четыре пакета успешно собраны в GitHub Actions. Их SHA-256 опубликованы в релизе в файле `SHA256SUMS`. Артефакты из GitHub Actions хранятся ограниченное время; релизные файлы доступны постоянно.

## Установка

Перед установкой убедитесь, что пакет предназначен для вашей версии OpenWrt и на устройстве достаточно места:

```sh
df -h /overlay
```

Скопируйте подходящий `.ipk` на роутер, затем установите его (пример для OpenWrt 21.02.7):

```sh
opkg install /tmp/uhub_0.5.1-2_openwrt-21.02.7_ath79-tiny_mips_24kc.ipk
/etc/init.d/uhub enable
/etc/init.d/uhub start
```

`opkg` должен иметь доступ к репозиториям вашей прошивки, чтобы при необходимости установить зависимости. Для этой сборки требуются OpenSSL и SQLite; набор системных библиотек зависит от выпуска OpenWrt. Не устанавливайте пакет, собранный для другой версии прошивки, только потому, что совпадает `mips_24kc`.

## Настройка

- Основной конфиг: `/etc/uhub/uhub.conf`
- Список плагинов: `/etc/uhub/plugins.conf`
- Служба: `/etc/init.d/uhub`
- Порт по умолчанию: `411/TCP`
- Лог сервера: `/var/log/uhub.log`

После изменения конфигурации перезапустите сервер:

```sh
/etc/init.d/uhub restart
```

Чтобы хаб был доступен извне, настройте разрешающее правило firewall и, если требуется, перенаправление порта `411/TCP`. TLS по умолчанию выключен; перед включением TLS укажите собственные пути к сертификату и приватному ключу в `uhub.conf`.

## TL-WR740N v4 и OpenWrt 19.07

Для TL-WR740N v4 целевой профиль зависит от выпуска OpenWrt: OpenWrt 19.07 использует `ar71xx/tiny`, более новые выпуски — `ath79/tiny`. Опубликованные пакеты собраны для `ath79/tiny`; отдельный пакет SDK OpenWrt 19.07 здесь **не собирался и не проверялся на роутере**.

Несмотря на одинаковую архитектуру `mips_24kc`, пакет для 21.02.7 не следует считать гарантированно совместимым с 19.07: отличаются системные библиотеки и ABI. Для установки на 19.07 требуется сборка именно SDK `ar71xx/tiny` этой версии либо проверка совместимости непосредственно на устройстве. Кроме того, проверьте свободное место во flash: роутеры этого класса имеют ограниченный объём памяти.

## Сборка

Для локальной сборки используйте исходники OpenWrt и feeds той же версии, что и целевая прошивка. Склонируйте этот репозиторий во временный каталог и скопируйте рецепт в дерево OpenWrt:

```sh
git clone https://github.com/dcbeelinekz2/uhub-openwrt.git /tmp/uhub-openwrt
mkdir -p package/uhub
cp -a /tmp/uhub-openwrt/Makefile /tmp/uhub-openwrt/files /tmp/uhub-openwrt/patches package/uhub/
make menuconfig
# Выберите Target System/Subtarget и Network > P2P > uhub
make package/uhub/compile V=s
```

Для воспроизводимой сборки опубликованных вариантов используйте workflow [Build uhub OpenWrt packages](https://github.com/dcbeelinekz2/uhub-openwrt/actions/workflows/build-package.yml). Он собирает матрицу `ath79/tiny` для перечисленных выше выпусков OpenWrt.

## Состав пакета

- `uhub` — ADC-хаб;
- `uhub-admin` и `uhub-passwd` — административные утилиты;
- плагины welcome, logging, chat history, topic и SQLite-аутентификации;
- конфигурация в `/etc/uhub` и init-служба procd.

Исходный код uHub распространяется по лицензии GPL-3.0; см. [лицензию upstream-проекта](https://github.com/janvidar/uhub/blob/master/COPYING).
