Когда в очередной сборке Windows 11 [убили](https://microsoftgraveyard.com/) WordPad это понравилось далеко не всем. Если вы тоже по нему скучаете, то наверняка пробовали искали альтернативы вроде [Jarte](https://www.jarte.com/). Но есть и другой путь — просто вытащить оригинальный `wordpad.exe` из ISO-образа Windows, где его ещё не потерли. Подойдёт любая [Windows 10 LTSC](https://massgrave.dev/windows_ltsc_links).

Открываем образ (с помощью [7-Zip](https://www.7-zip.org/), например) в
`*.iso\sources\install.wim\Program Files\Windows NT\` и копируем папку `Accessories\`.

Итог — полностью рабочий оригинальный WordPad размером в ~3 МБ 😎  
А если рядом с `wordpad.exe` создать и выполнить `.bat` ниже, то можно добавить и пункт в контекстное меню.

```batch
@echo off
:: Use /u to undo changes
if /i "%1"=="/u" goto undo

reg add "HKCU\Software\Classes\SystemFileAssociations\.rtf\shell\wordpad" /v "MUIVerb" /d "Edit in WordPad" /f
reg add "HKCU\Software\Classes\SystemFileAssociations\.rtf\shell\wordpad" /v "Icon" /d "%~dp0wordpad.exe" /f
reg add "HKCU\Software\Classes\SystemFileAssociations\.rtf\shell\wordpad\command" /ve /d "\"%~dp0wordpad.exe\" \"%%1\"" /f && (color A & timeout 1) || (echo. & pause)
exit

:undo
reg delete "HKCU\Software\Classes\SystemFileAssociations\.rtf\shell\wordpad" /f && (color A & timeout 1) || (echo. & pause)
```