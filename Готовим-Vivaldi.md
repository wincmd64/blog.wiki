В этой заметке я делюсь своим методом установки и настройки браузера [Vivaldi](https://vivaldi.com).

## Установка
В [инсталляторе](https://vivaldi.com/ru/download/?platform=windows), можно выбрать тип `Автономно`, причем назначить по-умолчанию и авто обновление при этом, будут работать.

## Настройка
Браузер [позволяет использовать](https://forum.vivaldi.net/topic/10549/modding-vivaldi) пользовательские `.css` для модификации интерфейса, чем мы сразу и займемся.

Для начала, переходим на страницу `vivaldi://experiments` и ставим галку `Allow for using CSS modifications`. Затем в настройках на вкладке `Внешний вид` указываем расположение папки с нашим .css-файлом.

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
Большинство перекликается с [Google Chrome](https://github.com/wincmd64/blog/wiki/Готовим-Google-Chrome)