В этой заметке поговорим про методы установки и настройки браузера [Mozilla Firefox](https://www.mozilla.org/firefox/all/).

## Установка
> Стабильные версии браузера выпускают в редакциях Latest (стандартная) и [ESR](https://support.mozilla.org/kb/perehod-na-firefox-extended-support-release-esr-dl) (нацелена на корпоративное использование). Какую выбрать - решать Вам, я лично остановился на ESR.

Можно скачать по прямой [постоянной](https://ftp.mozilla.org/pub/firefox/releases/latest-esr/README.txt) ссылке последнюю версию. К примеру: https://download.mozilla.org/?product=firefox-esr-latest&os=win64&lang=en-US. Либо через [winget](https://github.com/wincmd64/blog/wiki/WinGet-и-Ко).

**Портативно** (ну почти): сам браузер можно не устанавливать, а просто распаковать - назначить по-умолчанию и авто обновление при этом, будут работать. При первом запуске используйте [ключ](https://wiki.mozilla.org/Firefox/CommandLineOptions#-P_.22profile_name.22) `-p` 
чтобы указать свой путь к папке профиля.

## Настройка
Все настройки браузера хранятся в папке профиля. Узнать её расположение можно открыв `about:support` > поле `Папка профиля`.

Чтобы иметь возможность для дальнейших кастомизаций, нужно перейти в адресной строке в `about:config`, ввести в поле поиска `toolkit.legacyUserProfileCustomizations.stylesheets` и переключить значение на `true`.

Тоже можно сделать и другим путем. В папке профиля есть файл `prefs.js` который хранит основные настройки. Если рядом с этим файлом создать `user.js`, то он будет "перекрывать" их на пользовательские. В нашем случае прописываем строку:
```js
user_pref("toolkit.legacyUserProfileCustomizations.stylesheets", true);
```
Вы можете расширить данный файл под свои нужды. К примеру, можно создать копию `prefs.js`, настроить браузер по своему вкусу, затем сравнить `prefs.js` с копией и перенести нужные строки в `user.js`. Таким образом, при последующих переустановках, Вы сможете подкидывать файл в профиль и сразу получить настроенный браузер.

## Моддинг
Идем дальше! Создадим в папке профиля каталог `chrome`, а в нем еще два текстовых файла `userChrome.css` и `userContent.css`. Первый служит для модификации элементов интерфейса окна браузера, а второй - внешнего вида веб-страниц.

Здесь открывается большое поле для творчества. Существует [немало сайтов](https://www.userchrome.org/find-user-style-recipes.html) с коллекциями всевозможных кастомных css. Если решите поэкспериментировать, то рекомендую не вставлять код в `userChrome.css` напрямую, а создавать каждый раз рядом новые .css. В самом же файле только указывать путь к ним, например:
```css
@import url(compact_extensions_panel.css);
@import url(iconized_main_menu.css);
```

## Расширения
Кроме [общего списка](https://github.com/wincmd64/blog/wiki/Топ-полезных-расширений-для-браузеров), так же будет полезны:

[Link Properties Plus WE](https://addons.mozilla.org/firefox/addon/link-properties-plus/). В перовую очередь, чтобы иметь возможность узнать дату файла на сервере.

[Translate Web Pages](https://addons.mozilla.org/firefox/addon/traduzir-paginas-web/). Онлайн-переводчик.