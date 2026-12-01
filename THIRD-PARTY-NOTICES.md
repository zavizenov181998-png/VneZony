# Сторонние компоненты VneZony

Код оболочки VneZony распространяется под [MIT](LICENSE). Фирменная графика описана в [BRANDING.md](BRANDING.md).

Полный архив `VneZony-Windows-x64.zip` содержит оболочку, .NET Desktop Runtime и комплект Flowseal. Вариант `VneZony-Windows-x64-App.zip` содержит оболочку и .NET Desktop Runtime. Для него комплект Flowseal 1.10.2 доступен на странице выпуска авторов.

| Компонент | Условия | Источник |
| --- | --- | --- |
| Flowseal Zapret Discord YouTube 1.10.2, включая стратегии, списки и сопутствующие данные | MIT. Уведомления Flowseal и bol-van сохранены. VneZony использует файлы из официального архива с фиксированной контрольной суммой. | [Выпуск 1.10.2](https://github.com/Flowseal/zapret-discord-youtube/releases/tag/1.10.2) · [Условия Flowseal](licenses/Flowseal.txt) |
| `winws.exe` | MIT, bol-van. Бинарник взят из указанного выпуска Flowseal и побайтно совпадает с Zapret v72.9 для Windows x64. | [Исходники Zapret v72.9](https://github.com/bol-van/zapret/tree/v72.9) |
| `WinDivert.dll` и `WinDivert64.sys` | Вариант WinDivert 2.2.2-A, Basil Hollis и участники. Для дистрибутива используются условия LGPL-3.0. | [Исходники WinDivert v2.2.2](https://github.com/basil00/WinDivert/tree/v2.2.2) · [Полный текст лицензий](licenses/WinDivert.txt) |
| `cygwin1.dll` | Cygwin 3.4.10-1 x86_64. Библиотека Cygwin API распространяется под LGPL-3.0-or-later с опубликованным Cygwin исключением для линковки. | [Исходный тег Cygwin 3.4.10](https://github.com/cygwin/cygwin/tree/89a1e4a573d40b233011402f42630b970ff71291) · [Условия Cygwin](https://cygwin.com/licensing.html) · [LGPL](licenses/Cygwin-LGPL.txt) · [GPL](licenses/Cygwin-GPL.txt) · [Newlib](licenses/Cygwin-Newlib.txt) |
| .NET 10 Desktop Runtime x64 | Условия .NET, лицензии и уведомления фактически использованных пакетов Microsoft в каталоге `licenses` архива. | [Сведения о лицензиях .NET](https://github.com/dotnet/core/blob/main/license-information.md) |

SHA-256 каждого из четырёх бинарников совпал с опубликованными значениями Zapret v72.9 для Windows x64. Сценарий сборки Zapret v72.9 использует WinDivert 2.2.2-A и архив Cygwin от 30 января 2024 года. Контрольная сумма `cygwin1.dll` также совпала с бинарником из пакета Cygwin 3.4.10-1. [Контрольные суммы Zapret v72.9](https://github.com/bol-van/zapret/releases/download/v72.9/sha256sum.txt) · [Сценарий сборки Zapret v72.9](https://github.com/bol-van/zapret/blob/v72.9/.github/workflows/build.yml)

Запакованные бинарники используются без изменений. Права на изучение, изменение и замену компонентов по их собственным лицензиям сохраняются. VneZony штатно запускает файлы, чьи контрольные суммы соответствуют поддерживаемой сборке.

Для полного комплекта разместите `VneZony-ThirdParty-Source.zip` рядом с архивом приложения в той же записи GitHub Releases. В архиве исходников находятся WinDivert v2.2.2, Zapret v72.9 и официальный исходный пакет Cygwin 3.4.10-1 с рецептом `cygwin.cygport`. Пользовательские списки во встроенной копии создаются пустыми.
