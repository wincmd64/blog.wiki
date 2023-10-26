В этой заметке я делюсь своим методом установки и настройки браузера [Mozilla Firefox](https://www.mozilla.org/firefox/all/).

## Установка
**Автоматически:** `winget install --id=Mozilla.Firefox.ESR -e` либо `choco install firefoxesr`

**Ручками:** получить прямую ссылку на скачивание последней версии можно из этого [README](https://ftp.mozilla.org/pub/firefox/releases/latest-esr/README.txt)

**Портативно:** сам браузер можно не устанавливать, а просто распаковать - назначить по-умолчанию и авто обновление при этом, будут работать. После этого, параметром [ком. строки](https://wiki.mozilla.org/Firefox/CommandLineOptions#-profile_.22profile_path.22) можно указать папку с профилем.

Еще вариант, воспользоваться [portableXX.dll](https://forum.ru-board.com/topic.cgi?forum=5&topic=50823&start=3497&limit=1&m=1#1) 

## Настройка
Для начала, найдем папку нашего профиля. Для этого, в адресной строке переходим в `about:profiles` и жмем на первую кнопку `Открыть папку`.
### user.js
Создаем тут файл `user.js` с таким содержанием:
```
user_pref("toolkit.legacyUserProfileCustomizations.stylesheets", true);
user_pref("browser.aboutConfig.showWarning", false);
user_pref("browser.tabs.loadBookmarksInBackground", true);
user_pref("browser.urlbar.decodeURLsOnCopy", true);
user_pref("browser.tabs.tabmanager.enabled", false);
```
Это будет быстрее чем построчное изменение в `about:config`. Подробнее узнать о этих параметрах можно в [firefox.js](https://searchfox.org/mozilla-release/source/browser/app/profile/firefox.js) и [all.js](https://searchfox.org/mozilla-release/source/modules/libpref/init/all.js).

Далее, создаем там же каталог `chrome`. В нем помещаем файл `userChrome.css`, который уменьшит неприлично большое меню закладок и `userContent.css`, который работает по аналогии расширения `Stylebot` (подсветка последний открытой ссылки).

### chrome\userChrome.css
```
#PlacesToolbar menuitem, #PlacesToolbar menu {
  appearance: none !important;
  min-height: 18px !important;
  padding: 2px !important;
}
```
### chrome\userContent.css
```
:any-link:focus {
    background-color: #ffff006b !important;
}
```

## Расширения
[Bitwarden](https://addons.mozilla.org/firefox/addon/bitwarden-password-manager/). Менеджер паролей.

[uBlock Origin](https://addons.mozilla.org/firefox/addon/ublock-origin/). Популярный блокировщик рекламы. Включаем также фильтр AdGuard Annoyances для подавления запросов использования cookie.

[Selection Search](https://addons.mozilla.org/firefox/addon/selection-search-ff/). Быстрый поиск через контекстное меню. Удобно назначить на СКМ.

[Awesome RSS](https://addons.mozilla.org/firefox/addon/awesome-rss/). Определяет, поддерживает ли сайт RSS.

[Return YouTube Dislike](https://addons.mozilla.org/firefox/addon/return-youtube-dislikes/). Название говорит само за себя.

[Youtube Playback Speed Control](https://addons.mozilla.org/firefox/addon/youtube-speed-control/). Добавляет кнопку управления скоростью воспроизведения.

[Copy All Tabs](https://addons.mozilla.org/firefox/addon/copy-all-tabs/). Позволяет скопировать адреса всех открытых вкладок. Удобно при переносе данных.

[WX Download Status Bar](https://addons.mozilla.org/firefox/addon/wx-download-status-bar/). Та самая полоса загрузки.

[Link Properties Plus WE](https://addons.mozilla.org/firefox/addon/link-properties-plus/). В перовую очередь, чтобы иметь возможность узнать дату файла на сервере. То, чего сильно не хватает в Хроме.

[Dark space](https://addons.mozilla.org/firefox/addon/nicothin-space/). Шикарная динамическая тема.