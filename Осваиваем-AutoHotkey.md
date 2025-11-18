Если у Вас в трее (а.к.а область уведомлений) еще не живет зеленая буква `H` - "тогда мы идем к вам!" (c)

[AutoHotkey](https://autohotkey.com) - бесплатный open-source язык сценариев. Прост в освоении. Поможет автоматизировать рутину Windows - переназначать клавиши, управлять окнами, файлами и папками, работать с буфером обмена и многое другое! Начать юзать очень просто: качаем https://www.autohotkey.com/download/ahk-v2.zip, распаковываем и создаем рядом текстовый файл в кодировке UTF-8 с тем же именем что и `.exe` только расширением `.ahk`. Т.е. если по-умолчанию файл называется `AutoHotkey64.exe` то создаем `AutoHotkey64.ahk`.

Пока мы еще ничего писать сами не умеем - просто подключим готовые решения. Первые две строки технические: указывают минимальную версию программы и запрещают повторный вызов скрипта.

```autohotkey
#Requires AutoHotkey v2.0
#SingleInstance Force

#Include NewTab.ahk
#Include LayoutSwitcher.ahk
```

На [NewTab.ahk](https://www.reddit.com/r/AutoHotkey/comments/1fvsm2y/force_windows_11_to_open_file_explorer_in_new_tab/) (нейминг произвольный) я наткнулся на [просторах редита](https://www.reddit.com/r/AutoHotkey/). Сохраняем рядом с `AutoHotkey64.ahk` и теперь при нажатии `Win+E` будет создаваться новая вкладка в Проводнике вместо нового окна.

[LayoutSwitcher.ahk](https://github.com/wincmd64/scripts/blob/main/LayoutSwitcher.ahk) уже моего авторства. Умеет переключать раскладку клавиатуры по гор.клавишам, причем очень легко кастомизировать под себя.

Окей, перед тем как начать экспериментировать самим добавим немного удобства:
```autohotkey
^!+e::Run('"X:\PathToEditor\AkelPad.exe" "' A_ScriptFullPath '"')
^!+r::Reload
```
Чтобы каждый раз не тянуться к менюшке в трее сделаем, чтобы по `Ctrl+Alt+Shift+E` открывался основной скрипт в нужном редакторе, а по `Ctrl+Alt+Shift+R` скрипт перезагружался.

Последнее можно сделать автоматом:
```autohotkey
lastTime := FileGetTime(A_ScriptFullPath)
SetTimer((*) => (FileGetTime(A_ScriptFullPath) != lastTime && Reload()), 1000)
```

## Hotstring
Я бы порекомендовал начать с [Hotstrings](https://www.autohotkey.com/docs/v2/Hotstrings.htm) - просто для понимания и довольно забавно на поиграться. Пишем где угодно (к примеру, авторизация на сайте) `@@` и тут же подставится наша почта.
```autohotkey
:t*:@@::MyMail@gmail.com
```
Играть можно как угодно под Ваши потребности:
```autohotkey
:t*:-0-::¯\_(ツ)_/¯
::ip.::ipconfig
:to:ff.::fastfetch.exe -c ff.jsonc
::pse.::{
    SendInput("psexec \\" A_Clipboard " -s cmd"  )
}
:*:]d::{
    Send FormatTime(, "yyyy.MM.dd")
}
```

## Hotkeys
Дальше нужно немного почитать [хелп](https://www.autohotkey.com/docs/v2/Hotkeys.htm) и запомнить что `!` это `Alt`, а `^` - это `Ctrl` и т.д. Идей - масса. К примеру, `PrintScreen` в Win11 хорош, но для случаев когда нужен расширенный редактор можно по `Ctrl+PrintScreen` добавить [IrfanView](https://www.irfanview.com):
```autohotkey
^PrintScreen::Run '"X:\PathTo\IrfanView\i_view64.exe" /capture=4 /clipcopy /silent'
```

Ну или еще как пример, управление громкостью с помощью `Ctrl` и колеса мыши.
```autohotkey
Ctrl & WheelUp:: {
    Loop 2
    Send "{Volume_Up}"
}
Ctrl & WheelDown:: {
    Loop 2
    Send "{Volume_Down}"
}
Ctrl & MButton:: {
    Send "{Volume_Mute}"
}
```

## Итог
Рассказывать можно еще долго. Я рекомендую посмотреть базовый [туториал](https://www.autohotkey.com/docs/v2/Tutorial.htm) и просто начать добавлять ф-л под свои задачи. Со временем, работу за ПК без `AutoHotkey` будет сложно представить 👍