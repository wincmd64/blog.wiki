Удобная история, авто-завершение ввода команд и файлов - это первое, что хочется видеть при работе в терминале. И если для CMD это решается установкой [Clink](https://github.com/chrisant996/clink) (`winget install clink`), то для PowerShell (профиль по-умолчанию в Win Terminal) нужно немного пройтись напильником.

Глобальная история хранится в `%APPDATA%\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt`. Но навигация "из коробки" - только стрелки вверх/вниз и F8. Чтобы исправить ситуацию:
* обновим модуль [PSReadLine](https://github.com/PowerShell/PSReadLine): `powershell.exe Install-Module PSReadLine -Scope CurrentUser -Force -Confirm:$false`
* в папке `%UserProfile%\Documents\WindowsPowerShell` создадим файл профиля `Microsoft.PowerShell_profile.ps1` с таким содержанием:
```powershell
Set-PSReadlineKeyHandler -Key Tab -Function MenuComplete 
Set-PSReadLineKeyHandler -Chord "Ctrl+RightArrow" -Function ForwardWord
```
*  и разрешим его загрузку: `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`

**Результат:** пишем _w_ → жмем _Ctrl+right_ → слово завершается подставляя _winget_. Ну или пишем _Get-b_ → `Tab` → нам предложат варианты вроде _Get-BitLockerVolume_. Вывод всей истории тоже можно - вот официальный [пример по F7](https://github.com/PowerShell/PSReadLine/blob/master/PSReadLine/SamplePSReadLineProfile.ps1). Подключить файлом можно скачав рядом и добавив:  
`. "$PSScriptRoot\SamplePSReadLineProfile.ps1"`