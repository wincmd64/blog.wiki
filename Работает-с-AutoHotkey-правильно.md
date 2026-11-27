Если у Вас в трее (а.к.а область уведомлений) еще не живет зеленая буква `H` - "тогда мы идем к вам!" (c)

[AutoHotkey](https://autohotkey.com) - бесплатный open-source язык сценариев. Поможет автоматизировать рутину Windows - переназначать клавиши, управлять окнами, файлами и папками, работать с буфером обмена и многое другое!

Прост в освоении. Рекомендую начать с базового [туториала](https://www.autohotkey.com/docs/v2/Tutorial.htm). Далее поиграться c [Hotstrings](https://www.autohotkey.com/docs/v2/Hotstrings.htm) и затем начать прикручивать полезные [хоткеи](https://www.autohotkey.com/docs/v2/Hotkeys.htm), вроде:
```autohotkey
; управление громкостью с помощью Shift и колеса мыши
+WheelUp::Send "{Volume_Up 2}"
+WheelDown::Send "{Volume_Down 2}"
+MButton::Send "{Volume_Mute}"
```

Если Вы хотите просто запустить уже готовый скрипт, то для этого нужен всего один `.exe` файл из https://www.autohotkey.com/download/ahk-v2.zip. Причем, если имя скрипта совпадает с именем `.exe` (вроде `AutoHotkey64.exe` и рядом `AutoHotkey64.ahk`) то `.exe` запустит именно его.

Для "потренироваться" этого хватит. А для повседневной работы, далее я расскажу как работать с AutoHotkey правильно с точки зрения безопасности и удобства, основанном на моем опыте.

## Установка

Установим, конечно же, с помощью `winget install AutoHotkey.AutoHotkey` - так вы сможете легко поддерживать ПО в [актуальном](https://github.com/wincmd64/blog/wiki/WinGet-и-Ко) состоянии. Кроме этого, установка дает возможность [безопасного](https://www.autohotkey.com/docs/v2/FAQ.htm#uac) запуска с помощью `AutoHotkey64_UIA.exe` вместо прямого запуска от админа.

Для автозагрузки, создадим ярлык в `shell:startup` на исполняемый файл с параметром содержащим путь до основного ahk-скрипта: `"C:\Program Files\AutoHotkey\v2\AutoHotkey64_UIA.exe" "x:\path\to\my.ahk"`.

## Основной скрипт

Основной файл (UTF-8) начинается с двух технических строк: указывает минимальную версию для работы и запрещает повторный вызов скрипта.
```autohotkey
#Requires AutoHotkey v2.0
#SingleInstance Force
```
Сразу после них я рекомендую добавить строку:
`Run('"C:\Program Files\AutoHotkey\v2\AutoHotkey64_UIA.exe" "' A_ScriptDir '\panic.ahk"') ; Ctrl+Alt+Shift+End`

Сам `panic.ahk` создадим рядом с основным файлом с таким содержанием:
```autohotkey
#Requires AutoHotkey v2.0
#SingleInstance Ignore
#NoTrayIcon

^!+End:: {  ; Ctrl+Alt+Shift+End kills every other running AutoHotkey script
    DetectHiddenWindows true
    me := ProcessExist()
    for hwnd in WinGetList("ahk_class AutoHotkey") {
        pid := WinGetPID(hwnd)
        if (pid != me)
            ProcessClose(pid)
    }
}
```
Что это дает? Если что-то пойдет не так — скрипт зависнет в бесконечном цикле, начнет сыпать окнами с ошибками или "залипнет" клавиша — нажатие `Ctrl+Alt+Shift+End` завершит все запущенные процессы AutoHotkey.

Далее, можно подключать [другие скрипты](https://github.com/wincmd64/scripts) с помощью [#Include](https://www.autohotkey.com/docs/v2/lib/_Include.htm), вроде:
```autohotkey
#Include *i LayoutSwitcher.ahk
#Include *i TaskbarClock.ahk
```

## Quality of Life
Что каждый раз после сохранения основного или подключенных файлов не тянутся к пункт `Reload` в меню трея можно добавить авто-перезапуск после сохранений:
```autohotkey
Files := [A_ScriptFullPath]
Loop Parse FileRead(A_ScriptFullPath), "`n", "`r"
    if RegExMatch(A_LoopField, 'i)^\s*#Include\s+\*i\s+"?(.+?)"?\s*$', &m) {
        p := StrReplace(m[1], "%A_ScriptDir%", A_ScriptDir)
        Files.Push(p ~= "^(\w:\\|\\\\)" ? p : A_ScriptDir "\" p)  ; make relative paths absolute
    }

Stamp() {
    s := ""
    for f in Files
        s .= (FileExist(f) ? FileGetTime(f) : "-") "|"
    return s
}

LastStamp := Stamp()
SetTimer(() => Stamp() != LastStamp && Reload(), 1000)
```
А вызов меню можно повесить на что то вроде `Ctrl+Shift+MButton`:  
`^+MButton::A_TrayMenu.Show()`

## Итог

В результате получается такая схема:
* AutoHotkey установлен через `winget` и обновляется вместе с остальным ПО;
* один основной скрипт запускается при входе в систему через `AutoHotkey64_UIA.exe` — без прав администратора, но с доступом к админским окнам;
* функциональность разнесена по отдельным файлам и подключается через #Include *i. Ненужный модуль достаточно убрать из папки, и основной скрипт продолжит работать;
«аварийная кнопка» Ctrl+Alt+Shift+End, если что-то пошло не так;
авто-перезапуск после сохранения: отредактировал, сохранил, и изменения уже работают.
Надеюсь, сказанное выше поможет Вам в комфортном освоении, а в будущем работу за ПК без `AutoHotkey` станет сложно представить 👍