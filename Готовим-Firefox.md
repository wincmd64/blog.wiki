В этой заметке поговорим про методы установки и настройки браузера [Mozilla Firefox](https://www.mozilla.org/firefox/all/).

## Установка
_Браузер существует (опуская различные варианты бета-версий) в стандартной и [ESR](https://support.mozilla.org/kb/perehod-na-firefox-extended-support-release-esr-dl) версии, нацеленной на корпоративное использование. Какую выбрать - решать Вам, я лично остановился на ESR._

**Автоматически:** `winget install --id=Mozilla.Firefox.ESR -e`

**Ручками:** как получить прямую ссылку на скачивание последней версии можно узнать из этого [README](https://ftp.mozilla.org/pub/firefox/releases/latest-esr/README.txt)

**Портативно:** сам браузер можно не устанавливать, а просто распаковать - назначить по-умолчанию и авто обновление при этом, будут работать. После этого, параметром [ком. строки](https://wiki.mozilla.org/Firefox/CommandLineOptions#-profile_.22profile_path.22) можно указать папку с профилем.

## Настройка
Далее, все операции будем производить в папке нашего профиля. Если не указали её явно, как это сказано выше, то найти расположение по-умолчанию можно так: в адресной строке переходим в `about:profiles` и жмем на первую кнопку `Открыть папку`.
### user.js
Создаем тут файл `user.js` с [таким содержанием](https://gist.github.com/wincmd64/57d2812e4d5b5c6ccd14520b48249e11). Это будет быстрее чем построчное изменение в `about:config`. Подробнее узнать о этих параметрах можно в [firefox.js](https://searchfox.org/mozilla-release/source/browser/app/profile/firefox.js) и [all.js](https://searchfox.org/mozilla-release/source/modules/libpref/init/all.js).

Далее, создаем там же каталог `chrome`. В нем помещаем файл `userChrome.css`, который уменьшит неприлично большое меню закладок и `userContent.css`, который работает по аналогии расширения `Custom Stylesheet & Script` (подсветка последний открытой ссылки).

### chrome\userChrome.css
```css
#PlacesToolbar menuitem, #PlacesToolbar menu {
  appearance: none !important;
  min-height: 18px !important;
  padding: 2px !important;
}
```
### chrome\userContent.css
```css
:any-link:focus { background-color: #ffff006b !important; }
```

## Расширения
Кроме [общего списка](https://github.com/wincmd64/blog/wiki/Топ-полезных-расширений-для-браузеров), так же будет полезен и [Link Properties Plus WE](https://addons.mozilla.org/firefox/addon/link-properties-plus/). В перовую очередь, чтобы иметь возможность узнать дату файла на сервере.
