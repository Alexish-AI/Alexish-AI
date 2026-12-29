**[English](https://github.com/Alexish-AI)** · **Русский**

Я создаю ИИ-помощников для разработчиков и малого бизнеса. С их помощью я разбираюсь в причинах программных сбоев, нахожу старые решения в переписке и готовлю ответы заказчикам.

## [Alexish MCP Desktop](https://github.com/Alexish-AI/alexish-mcp-desktop/blob/main/README.ru.md) для Windows

**[Скачать 0.7.2 для Windows x64](https://github.com/Alexish-AI/alexish-mcp-desktop/releases/download/v0.7.2/Alexish-MCP-Desktop-Setup-0.7.2.exe)** · [Установка](https://github.com/Alexish-AI/alexish-mcp-desktop/blob/main/README.ru.md#setup) · [Все 39 инструментов с примерами](https://github.com/Alexish-AI/alexish-mcp-desktop/blob/main/README.ru.md#tools)

Подключите ChatGPT к компьютеру через туннель OpenAI. Прямо в чате можно показать ошибку в окне программы, сравнить файлы, проверить изменения в Git или поручить задачу DeepSeek Harness и сверить результат с заданием.

> «При экспорте снова появилась ошибка. Прочитай сообщение в открытом окне. Найди связанное событие в журнале Windows и скажи, что проверить в первую очередь. Пока ничего не меняй».

Desktop работает без отдельного сервера и поддерживает 11 языков. Понадобится рабочее пространство ChatGPT с доступом к пользовательским серверам MCP и туннелям. Подключать DeepSeek Harness необязательно. Python, Tk и клиент туннеля входят в установщик.

**Вы сами выбираете, что показать.** Начните с одного окна в режиме «Только просмотр». Управление мышью и клавиатурой разрешается отдельно. По умолчанию Desktop запрашивает подтверждение команд PowerShell. Для доверенного подключения можно один раз включить [полный доступ без подтверждений](https://github.com/Alexish-AI/alexish-mcp-desktop/blob/main/README.ru.md#permissions).

[Описание выпуска](https://github.com/Alexish-AI/alexish-mcp-desktop/releases/tag/v0.7.2) · [SHA-256](https://github.com/Alexish-AI/alexish-mcp-desktop/releases/download/v0.7.2/SHA256SUMS.txt) · [Форум MCP Desktop](https://github.com/Alexish-AI/alexish-mcp-desktop/discussions) · [Сообщить об ошибке](https://github.com/Alexish-AI/alexish-mcp-desktop/issues)

## [Alexish NetScope](https://github.com/Alexish-AI/alexish-netscope-windows) для Windows

**[Скачать установщик 0.3.0 (EXE)](https://github.com/Alexish-AI/alexish-netscope-windows/releases/download/v0.3.0/Alexish-NetScope-Setup-0.3.0.exe)** · **[Скачать портативную версию 0.3.0 (ZIP)](https://github.com/Alexish-AI/alexish-netscope-windows/releases/download/v0.3.0/Alexish-NetScope-0.3.0-Windows.zip)** · [Инструкция](https://github.com/Alexish-AI/alexish-netscope-windows#readme) · [Форум](https://github.com/Alexish-AI/alexish-netscope-windows/discussions)

**NetScope и установщик поддерживают 11 языков.** Язык интерфейса можно сменить в настройках без перезапуска. В журнале можно отдельно выбрать язык отчёта для техподдержки.

Два столбика в системном трее показывают состояние интернета и VPN. Щелчок по значку открывает панель с шестью ленточными самописцами. У каждого канала три прибора. Первый показывает замер или оценку ширины канала, второй — текущий трафик в обе стороны, третий — пинг. Без VPN остаются один столбик и три самописца.

![15 минут записи на панели NetScope. Слева — ширина канала, трафик и пинг интернета, справа — те же показатели VPN](https://raw.githubusercontent.com/Alexish-AI/Alexish-AI/main/assets/netscope.webp)

**Когда отключился VPN, работал ли сам интернет?** Нажмите **Ctrl+J** на панели и дважды щёлкните по событию в журнале. Лента покажет оба канала в момент сбоя. В журнале можно посмотреть вероятную причину и сохранить отчёт для техподдержки в HTML или TXT.

Обе версии работают в Windows 10 и 11 и используют общую историю за семь суток на вашем компьютере.

## Другие проекты

| Проект | Что умеет |
| --- | --- |
| **[Alexish Archive](https://github.com/Alexish-AI/alexish-archive-windows/blob/main/README.md)**<br>[Скачать 1.0.0 для Windows x64](https://github.com/Alexish-AI/alexish-archive-windows/releases/tag/v1.0.0) | Собирает выгрузки ChatGPT, Claude, Gemini, Grok и DeepSeek в локальный архив. Помогает найти принятое раньше решение и открыть приложенный к переписке файл. |
| **[Alexish Desktop](https://github.com/Alexish-AI/alexish-desktop/blob/main/README.ru.md)**<br>Рабочий прототип | Цифровой компаньон для Windows. Персонаж меняет позу в паузах между репликами. Готовые клипы воспроизводятся на центральном процессоре. |
| **[Ника](https://github.com/Alexish-AI/alexish-nika/blob/main/README.ru.md)**<br>Ограниченный доступ | Разбирает голосовую заметку в Telegram после звонка клиенту. Выделяет детали заказа, подсказывает, каких размеров не хватает, и готовит черновик ответа. |
| **[Alexish AI Box](https://github.com/Alexish-AI/alexish-ai-box/blob/main/README.ru.md)**<br>Лабораторный прототип | Ищет ответы в документах на сервере компании. Например, помогает проверить, относится ли гарантия к нужному артикулу, и показывает фрагмент документа. |
| **[AlePer](https://github.com/Alexish-AI/aleper/blob/main/README.ru.md)**<br>Исследовательский прототип | Агент для браузера. Заполняет заявку на расчёт стоимости, запрашивает разрешение на отправку и проверяет, подтвердил ли сайт получение заявки. |

## Обратная связь

[Форум](https://github.com/Alexish-AI/Alexish-AI/discussions) · [Задать вопрос](https://github.com/Alexish-AI/Alexish-AI/discussions/new?category=q-a) · [Предложить идею](https://github.com/Alexish-AI/Alexish-AI/discussions/new?category=ideas) · [contact@alexish.ru](mailto:contact@alexish.ru)
