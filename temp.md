## Осваиваем AutoHotkey
Если у Вас в трее (а.к.а область уведомлений) еще не живет зеленая буква `H` - "тогда мы идем к вам!" (c)

[AutoHotkey](https://autohotkey.com) - бесплатный open-source язык сценариев. Прост в освоении. Поможет автоматизировать рутину Windows - переназначать клавиши, управлять окнами, файлами и папками, работать с буфером обмена и многое другое! Начать юзать очень просто: качаем https://www.autohotkey.com/download/ahk-v2.zip, распаковываем и создаем рядом текстовый файл в кодировке UTF-8 с тем же именем что и `.exe` только расширением `.ahk`. Т.е. если по-умолчанию файл называется `AutoHotkey64.exe` то создаем `AutoHotkey64.ahk`.

Пока мы еще ничего писать сами не умеем - просто подключим готовые решения. Первые две строки технические: указывают минимальную версию программы и запрещают повторный вызов скрипта.

```autohotkey
#Requires AutoHotkey v2.0
#SingleInstance Force

#Include NewTab.ahk
#Include LayoutSwitcher.ahk
```

На [NewTab.ahk](https://www.reddit.com/r/AutoHotkey/comments/1fvsm2y/force_windows_11_to_open_file_explorer_in_new_tab/) я наткнулся на [просторах редита](https://www.reddit.com/r/AutoHotkey/). Сохраняем рядом с `AutoHotkey64.ahk` и теперь при нажатии `Win+E` будет создаваться новая вкладка в Проводнике вместо нового окна.

[LayoutSwitcher.ahk](https://github.com/wincmd64/scripts/blob/main/LayoutSwitcher.ahk) уже моего авторства. Умеет переключать раскладку клавиатуры по гор.клавишам, причем очень легко кастомизировать под себя.