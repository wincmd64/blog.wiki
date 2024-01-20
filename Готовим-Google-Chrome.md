В этой заметке я делюсь своим методом установки и настройки браузера [Google Chrome](https://www.google.com/chrome/).

## Установка
**Автоматически:** `winget install --id=Google.Chrome  -e` либо `choco install googlechrome`

**Портативно:** последнюю версию [от сюда](http://viewver.coolpage.biz/chrome_win_stable_64bit.php) разархивируем и подкидываем [version.dll](https://github.com/Bush2021/chrome_plus)

## Windows 7
Последняя рабочая версия для legacy-систем - 109, билд который периодически обновляется. Получить прямую ссылку на скачивание не самая простая задача, поэтому, я набросал небольшой [скрипт](https://gist.github.com/wincmd64/38a0cdf5c8a2174d63cc49e8251a9689). Убрать предупреждение об устаревшей версии можно так:
`reg add "HKLM\Software\Policies\Google\Chrome" /v SuppressUnsupportedOSWarning /t REG_DWORD /d 1 /f`

Еще вариант, использовать браузер [supermium](https://github.com/win32ss/supermium/releases).

## Как сделать скриншот всей страницы
Для PDF жмем `Ctrl+P` и выбираем `Сохранить как PDF`. Если нужно в PNG, то жмем `F12`, затем `Ctrl+Shift+P` и пишем _screenshot_ для выбора нужного варианта.

## Расширения
[Bitwarden](https://chrome.google.com/webstore/detail/bitwarden-free-password-m/nngceckbapebfimnlniiiahkandclblb). Менеджер паролей.

[uBlock Origin](https://chrome.google.com/webstore/detail/ublock-origin/cjpalhdlnbpafiamejdnhcphjbkeiagm). Популярный блокировщик рекламы. Включаем также фильтр `AdGuard Annoyances` для подавления запросов использования cookie.

[Selection Search](https://chrome.google.com/webstore/detail/selection-search/gipnlpdeieaidmmeaichnddnmjmcakoe). Быстрый поиск через контекстное меню. Удобно назначить на СКМ.

[Сохранить изображение как](https://chrome.google.com/webstore/detail/save-image-as-type/gabfmnliflodkdafenbcpjdlppllnemd). Сохраняем изображение в нужном формате сразу из контекстного меню. Удобно для .webp

[Erinome RSS Detector](https://chrome.google.com/webstore/detail/erinome-rss-detector/ebopppnmnflknmniiaggblaekaahmohl). Определяет, поддерживает ли сайт RSS.

[Copy Tab Info](https://chrome.google.com/webstore/detail/copy-tab-info/lppcgkhgnfalmlnhkjgdfmkhhgdilfdd). Позволяет скопировать адреса всех открытых вкладок. Удобно при переносе данных.

[Copy Unicode URLs](https://chrome.google.com/webstore/detail/copy-unicode-urls/fnbbfiapefhkicjhecnoepbijhanpkjp). Юникодные ссылки копируются в читабельном виде.

[Custom Stylesheet & Script](https://chrome.google.com/webstore/detail/custom-stylesheet-script/hojkciooaohipljgobfikbkjcehockld). Использую для подсветки последний открытой ссылки. Это удобно, когда после открытия ссылки в новой вкладке нужно вернутся и не искать глазами уже посещенную.
`a:focus {outline: 1px dashed #cc33ff; background-image: none !important;}`

### только Google Chrome

[Always Clear Downloads in Chrome](https://chrome.google.com/webstore/detail/always-clear-downloads-in/efoelbbfbknfhpmgclpcdbkoieedkkai). Скрывает панель загруженных файлов через заданный интервал времени. Саму панель нужно предварительно активировать: `reg add "HKLM\Software\Policies\Google\Chrome" /v DownloadBubbleEnabled /t REG_DWORD /d 0 /f`

[Don't add custom search engines](https://chrome.google.com/webstore/detail/dont-add-custom-search-en/dnodlcololidkjgbpeoleabmkocdhacc). Запрещает самопроизвольное добавление поисковых систем.

[Aura Theme](https://chromewebstore.google.com/detail/aura-theme/ddipnaombfnagpagnpdkdinoekfhfjoh). Неплохая тема оформления.

### для YouTube

[SponsorBlock](https://chromewebstore.google.com/detail/mnjggcdmjocbbbhaepdhchncahnbgone). Пропускает спонсорские вставки.

[Return YouTube Dislike](https://chromewebstore.google.com/detail/return-youtube-dislike/gebbhagfogifgggkldgodflihgfeippi). Название говорит само за себя.

[Youtube Playback Speed Control](https://chrome.google.com/webstore/detail/youtube-playback-speed-co/hdannnflhlmdablckfkjpleikpphncik). Добавляет кнопку управления скоростью воспроизведения.