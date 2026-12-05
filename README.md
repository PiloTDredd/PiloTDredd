<p align="center">
  <img src="assets/banner.svg" width="100%" alt="PILOTDREDD — independent software studio">
</p>

<p align="center">
  <b>PILOTDREDD</b> — независимая студия, которая делает бесплатные и аккуратные программы для Windows.<br>
  Без рекламы, подписок и телеметрии. Открытый исходный код.<br>
  <sub>Independent software studio building free, clean Windows tools — no ads, no subscriptions, no telemetry. Open source.</sub>
</p>

<p align="center">
  <a href="#dreddzapret">DreddZapret</a> <sup>new</sup> ·
  <a href="#ipa-pilotdredd">IPA PILOTDREDD</a> ·
  <a href="#dredd-cleaner">Dredd Cleaner</a> ·
  <a href="#dredd-menu">Dredd Menu</a> ·
  <a href="#другие-проекты">Другие проекты</a> ·
  <a href="#стек">Стек</a> ·
  <a href="#контакты">Контакты</a>
</p>

<img src="assets/divider.svg" width="100%" alt="">

## DreddZapret

<sub>WINDOWS 10/11 · C# · .NET 10 · WPF · PORTABLE · MIT · NEW</sub>

Discord и YouTube без танцев с бубном. Оболочка для [zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube): одной кнопкой перебирает все стратегии и оставляет ту, где у вас лучше всего работают Discord и YouTube. Служба с автозапуском, сторож связи, диагностика конфликтов (VPN, GoodbyeDPI, Adguard) и обновление движка в один клик.

<sub>One-click GUI for zapret-discord-youtube: auto-picks the best strategy for your ISP, runs as a Windows service, watches the connection and diagnoses conflicts.</sub>

<a href="https://github.com/PiloTDredd/DreddZapret"><img src="https://raw.githubusercontent.com/PiloTDredd/DreddZapret/main/docs/social-preview.png" width="100%" alt="DreddZapret — главное окно"></a>

<p>
<a href="https://github.com/PiloTDredd/DreddZapret/releases/latest"><img src="https://img.shields.io/github/v/release/PiloTDredd/DreddZapret?style=flat-square&label=version&color=7c3aed" alt="version"></a>
<a href="https://github.com/PiloTDredd/DreddZapret/releases"><img src="https://img.shields.io/github/downloads/PiloTDredd/DreddZapret/total?style=flat-square&label=downloads&color=16a34a" alt="downloads"></a>
<a href="https://www.virustotal.com/gui/file/d6883370ee0e955a53e76c3247ce83feea8061d5c7d1c3960a6ceaf52654a5c9"><img src="https://img.shields.io/badge/VirusTotal-0%20detections-2f81f7?style=flat-square" alt="VirusTotal"></a>
</p>

**[Скачать](https://github.com/PiloTDredd/DreddZapret/releases/latest/download/DreddZapret.exe)** · [Исходный код](https://github.com/PiloTDredd/DreddZapret) · [Сообщить о проблеме](https://github.com/PiloTDredd/DreddZapret/issues/new/choose)

<sub>Движок — <a href="https://github.com/Flowseal/zapret-discord-youtube">Flowseal/zapret-discord-youtube</a> и <a href="https://github.com/bol-van/zapret">bol-van/zapret</a>. Программа не форк: скачивает официальный релиз и работает поверх него.</sub>

<img src="assets/divider.svg" width="100%" alt="">

## IPA PILOTDREDD

<sub>WINDOWS 10/11 · POWERSHELL 5.1 + WPF · PORTABLE · MIT</sub>

Библиотека покупок App Store на Windows. Все приложения вашего Apple ID — с иконками, версиями и честными статусами. Подключите iPhone по кабелю или Wi‑Fi: программа покажет, чего на нём нет и что пора обновить, и поставит нужное одной кнопкой.

<sub>Your own Apple ID purchase history as a Windows library: download any available IPA version and install it on iPhone/iPad over cable or Wi‑Fi.</sub>

<a href="https://github.com/PiloTDredd/IPA_PILOTDREDD"><img src="https://raw.githubusercontent.com/PiloTDredd/IPA_PILOTDREDD/main/docs/images/home_dark.png" width="100%" alt="IPA PILOTDREDD — главный экран"></a>

**[Скачать](https://github.com/PiloTDredd/IPA_PILOTDREDD/releases/latest)** · [Исходный код](https://github.com/PiloTDredd/IPA_PILOTDREDD) · [Безопасность](https://github.com/PiloTDredd/IPA_PILOTDREDD/blob/main/docs/SECURITY.md) · [Изменения](https://github.com/PiloTDredd/IPA_PILOTDREDD/blob/main/CHANGELOG.md)

<sub>Основан на <a href="https://github.com/kda2495/IPA_Downloader">IPA Downloader</a> (kda2495), использует ipatool-cpp и libimobiledevice. Работает только с покупками вашего Apple ID.</sub>

<img src="assets/divider.svg" width="100%" alt="">

## Dredd Cleaner

<sub>WINDOWS 10/11 · C# · .NET 8 · WPF · PORTABLE · MIT</sub>

Клинер в родном стиле Windows 11. Сначала анализ, потом удаление — видно каждую категорию и каждый файл. Без «эвристик» и чистки реестра. Внутри также автозагрузка и удаление программ.

<sub>A careful Windows 10/11 cleaner: analyze first, then delete exactly what was shown. Startup manager and uninstaller included.</sub>

<a href="https://github.com/PiloTDredd/DreddCleaner"><img src="https://raw.githubusercontent.com/PiloTDredd/DreddCleaner/main/docs/clean-dark.png" width="100%" alt="Dredd Cleaner — результат анализа"></a>

**[Скачать](https://github.com/PiloTDredd/DreddCleaner/releases/latest)** · [Исходный код](https://github.com/PiloTDredd/DreddCleaner)

<img src="assets/divider.svg" width="100%" alt="">

## Dredd Menu

<sub>WINDOWS 10/11 · C# · .NET 8 · WPF · PORTABLE · MIT</sub>

Настройка правого клика Windows. Включайте и выключайте пункты, добавляйте свои, смотрите предпросмотр до применения. Перед каждым изменением — бэкап, откат одной кнопкой. Поддерживает новое меню Windows 11.

<sub>Windows context menu tuner: toggle items, add your own, preview before applying, roll back with one click.</sub>

<a href="https://github.com/PiloTDredd/DreddMenu"><img src="https://raw.githubusercontent.com/PiloTDredd/DreddMenu/main/docs/desktop-dark.png" width="100%" alt="Dredd Menu — меню рабочего стола с предпросмотром"></a>

**[Скачать](https://github.com/PiloTDredd/DreddMenu/releases/latest)** · [Исходный код](https://github.com/PiloTDredd/DreddMenu)

<img src="assets/divider.svg" width="100%" alt="">

## Другие проекты

| Проект | Что делает | Стек |
|---|---|---|
| [site-guard](https://github.com/PiloTDredd/site-guard) | Ночные бэкапы сайта и мониторинг (доступность, SSL, диск) с уведомлениями в Telegram. Без внешних сервисов. | Python 3 · Bash · systemd |
| [geshtalt-web](https://github.com/PiloTDredd/geshtalt-web) | Шаблон одностраничного сайта. | HTML · CSS |

## Стек

| Направление | Технологии |
|---|---|
| Desktop | C# · .NET 8 / .NET 10 · WPF · [WPF‑UI](https://github.com/lepoco/wpfui) |
| Автоматизация | PowerShell 5.1 · Bash |
| iOS‑инструменты | ipatool‑cpp · libimobiledevice |
| Сети | zapret / winws · WinDivert · службы Windows |
| Серверы | Linux · Python 3 · systemd · Telegram Bot API |
| CI / релизы | GitHub Actions · GitHub Releases |

## Принципы

- **Бесплатно** — без рекламы, подписок и «PRO‑версий».
- **Прозрачно** — открытый исходный код, без телеметрии.
- **Обратимо** — сначала показать, потом менять; бэкапы и откат там, где программа что‑то меняет в системе.
- **Портативно** — один exe или архив, без установки.

## Контакты

- Telegram — [@pilotdredd](https://t.me/pilotdredd)
- Вопросы и ошибки — Issues в репозитории нужной программы
- Поддержать проекты — [CloudTips](https://pay.cloudtips.ru/p/129557e1)

<img src="assets/divider.svg" width="100%" alt="">

<p align="center"><sub>© PILOTDREDD · Все программы бесплатные</sub></p>
