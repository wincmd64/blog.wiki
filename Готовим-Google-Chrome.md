В этой заметке я делюсь своим методом установки и настройки браузера [Google Chrome](https://www.google.com/chrome/).

## Установка
**Автоматически:** `winget install --id=Google.Chrome  -e`

## Как сделать скриншот всей страницы
Для PDF жмем `Ctrl+P` и выбираем `Сохранить как PDF`.

Для PNG - удерживая `Ctrl+Shift` жмем последовательно `p`, затем `i`. Пишем `cfu` > предложит команду `Capture full size screenshot`.

## Расширения
Кроме [общего списка](https://github.com/wincmd64/blog/wiki/Топ-полезных-расширений-для-браузеров), так же будет полезны:

[Copy Unicode URLs](https://chrome.google.com/webstore/detail/copy-unicode-urls/fnbbfiapefhkicjhecnoepbijhanpkjp). Юникодные ссылки копируются в читабельном виде.

[Custom Stylesheet & Script](https://chrome.google.com/webstore/detail/custom-stylesheet-script/hojkciooaohipljgobfikbkjcehockld). Использую для подсветки последний открытой ссылки. Это удобно, когда после открытия ссылки в новой вкладке нужно вернутся и не искать глазами уже посещенную.
`a:focus {outline: 1px dashed #cc33ff; background-image: none !important;}`

[Always Clear Downloads in Chrome](https://chrome.google.com/webstore/detail/always-clear-downloads-in/efoelbbfbknfhpmgclpcdbkoieedkkai). Скрывает панель загруженных файлов через заданный интервал времени. Саму панель нужно предварительно активировать: `reg add "HKLM\Software\Policies\Google\Chrome" /v DownloadBubbleEnabled /t REG_DWORD /d 0 /f`

[Don't add custom search engines](https://chrome.google.com/webstore/detail/dont-add-custom-search-en/dnodlcololidkjgbpeoleabmkocdhacc). Запрещает самопроизвольное добавление поисковых систем.



