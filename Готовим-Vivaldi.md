В этой заметке я делюсь своим методом установки и настройки браузера [Vivaldi](https://vivaldi.com).

## Установка
В [инсталляторе](https://vivaldi.com/ru/download/?platform=windows), можно выбрать тип `Автономно`, причем назначить по-умолчанию и авто обновление при этом, будут работать.

## Настройка
Браузер [позволяет использовать](https://forum.vivaldi.net/topic/10549/modding-vivaldi) пользовательские `.css` для модификации интерфейса, чем мы сразу и займемся.

Для начала, переходим на страницу `vivaldi://experiments` и ставим галку `Allow for using CSS modifications`. Затем в настройках на вкладке `Внешний вид` указываем расположение папки с нашим .css-файлом(и).

К примеру, вот так можно скрыть кнопку в верхнем левом углу (меню можно вызывать по клавише `Alt`):
```
#browser:has(.vivaldi-v) {--menuWidth: 0px; }
button.vivaldi { display: none; }
```
...а вот так, выделить другим цветом текст вкладок:
```
#browser .tab-position .tab.active .title { color: yellow; }
#browser .tab-position .tab:not(.active):hover { color: #ffff66; }
```

Кто сильно скучает по папке `Все закладки` справа, как в Chrome, то это тоже [можно сделать](https://forum.vivaldi.net/topic/88400/chromium-style-other-bookmarks-bookmark-bar-folder).

## Расширения
[Bitwarden](https://chrome.google.com/webstore/detail/bitwarden-free-password-m/nngceckbapebfimnlniiiahkandclblb). Менеджер паролей.

[uBlock Origin](https://chrome.google.com/webstore/detail/ublock-origin/cjpalhdlnbpafiamejdnhcphjbkeiagm). Популярный блокировщик рекламы. Включаем также фильтр `AdGuard Annoyances` для подавления запросов использования cookie.

[Selection Search](https://chrome.google.com/webstore/detail/selection-search/gipnlpdeieaidmmeaichnddnmjmcakoe). Быстрый поиск через контекстное меню. Удобно назначить на СКМ.

[Сохранить изображение как](https://chrome.google.com/webstore/detail/save-image-as-type/gabfmnliflodkdafenbcpjdlppllnemd). Сохраняем изображение в нужном формате сразу из контекстного меню. Удобно для .webp

[Dislikes in YouTube](https://chrome.google.com/webstore/detail/dislikes-in-youtube/eceopaelphbfmnnfgopkggjlkiflihjf). Название говорит само за себя.

[Youtube Playback Speed Control](https://chrome.google.com/webstore/detail/youtube-playback-speed-co/hdannnflhlmdablckfkjpleikpphncik). Добавляет кнопку управления скоростью воспроизведения.

[Copy Tab Info](https://chrome.google.com/webstore/detail/copy-tab-info/lppcgkhgnfalmlnhkjgdfmkhhgdilfdd). Позволяет скопировать адреса всех открытых вкладок. Удобно при переносе данных.

[Custom Stylesheet & Script](https://chrome.google.com/webstore/detail/custom-stylesheet-script/hojkciooaohipljgobfikbkjcehockld). Использую для подсветки последний открытой ссылки. Это удобно, когда после открытия ссылки в новой вкладке нужно вернутся и не искать глазами уже посещенную.
`a:focus {outline: 1px dashed #cc33ff; background-image: none !important;}`
