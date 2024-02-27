В этой заметке поговорим про методы установки и настройки браузера [Mozilla Firefox](https://www.mozilla.org/firefox/all/).

## Установка
_Стабильные версии браузера выпускают в редакциях Latest (стандартная) и [ESR](https://support.mozilla.org/kb/perehod-na-firefox-extended-support-release-esr-dl) (нацелена на корпоративное использование). Какую выбрать - решать Вам, я лично остановился на ESR._

**Автоматически:** `winget install --id=Mozilla.Firefox.ESR -e`

**Ручками:** как получить прямую ссылку на скачивание последней версии можно узнать из этого [README](https://ftp.mozilla.org/pub/firefox/releases/latest-esr/README.txt)

**Портативно:** сам браузер можно не устанавливать, а просто распаковать - назначить по-умолчанию и авто обновление при этом, будут работать. После этого, параметром [ком. строки](https://wiki.mozilla.org/Firefox/CommandLineOptions#-profile_.22profile_path.22) можно указать папку с профилем.

## Настройка
Все настройки браузера хранятся в папке профиля. Если Вы не указали его, как это сказано выше, то найти расположение по-умолчанию можно так: в адресной строке переходим в `about:profiles` и жмем на первую кнопку `Открыть папку`.

Чтобы разблокировать дальнейшее "поле для творчества" нам надо перейти в адресной строке в `about:config`, ввести в поле поиска `toolkit.legacyUserProfileCustomizations.stylesheets` и переключить значение на `true`.

Тоже можно сделать и другим путем. В папке профиля есть файл `prefs.js` который хранит основные настройки. Если рядом с этим файлом создать `user.js`, то он будет "перекрывать" их на пользовательские. В нашем случае прописываем строку:
```js
user_pref("toolkit.legacyUserProfileCustomizations.stylesheets", true);
```

## Моддинг
Теперь, создадим в папке профиля каталог `chrome`, а в нем еще два текстовых файла `userChrome.css` и `userContent.css`. Первый служит для модификации элементов интерфейса окна браузера, а второй - внешнего вида веб-страниц.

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
