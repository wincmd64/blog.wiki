Как ни странно, но до сих пор можно встретить людей, которые по-старинке скачивают программы по разным сайтам, а затем устанавливают их методично прожимая _далее-далее-..._ Но ведь с появлением менеджеров пакетов - это все давно в прошлом. Для тех, кто еще не в курсе - сейчас все по порядку расскажу.

## winget
Консольная утилита [winget](https://learn.microsoft.com/ru-ru/windows/package-manager/winget/) встроена в Windows ≥10 и крайне проста в использовании. Давайте сразу на примере найдем и установим текстовый редактор [Notepad++](https://notepad-plus-plus.org/). Открываем консоль и пишем: `winget search Notepad++` Примерный вывод работы команды:
```powershell
Имя          ИД                   Версия Совпадение     Источник
----------------------------------------------------------------
Notepad++    Notepad++.Notepad++  8.6.4                 winget
Notepad Next dail8859.NotepadNext 0.7    Tag: notepad++ winget
```
Теперь устанавливаем подставляя значение из колонки `ИД`: `winget install Notepad++.Notepad++`. В колонке `Источник` также может быть и msstore. Соотв. команда будет `winget install 9NBLGGH1ZBKW --accept-package-agreements` (установка [Динамической темы](https://apps.microsoft.com/detail/9nblggh1zbkw)).

Таким образом, Вы можете сформировать список нужного Вам софта и установить все одной командой. В примере: Notepad++, медиа плеер MPC-HC и библиотеки VC Redist:
```
winget install Notepad++.Notepad++ clsid2.mpc-hc Microsoft.VCRedist.2015+.x64
```
Также, одной командой, можно обновить махом все установленные программы до актуальных версий: `winget upgrade --all`

Ну а просто погулять по репозиторию и в наглядном виде поискать что-то полезное для себя поможет сайт [winstall.app](https://winstall.app)

> [!NOTE]
> Если команда `winget` не сработала, проверьте установлен ли [App Installer](https://apps.microsoft.com/detail/9nblggh4nns1). Для LTSC-версии предварительно потребуется установить MS Store командой `wsreset -i`.

## Сторонние менеджеры
Не winget-ом едины! К примеру, установить [chocolatey](https://chocolatey.org) можно [одной командой](https://chocolatey.org/install). Далее все почти тоже самое. Есть и `search` и `install`: `choco install googlechrome`.

Также, можно использовать [scoop](https://scoop.sh/) с очень похожем функционалом.

## А через GUI?
Если вместо консоли хотите использовать графический интерфейс - есть насколько вариантов. К примеру, такое умеет модуль [Палитра команд](https://learn.microsoft.com/windows/powertoys/command-palette/overview) в PowerToys.

Еще вариант - [UniGetUI](https://github.com/marticliment/UniGetUI). Причем, он не ограничен одним лишь `winget` и поддерживает работу сразу с десятком других репозиториев!

## А по сети?
Можно. Понадобится также [PsExec](https://live.sysinternals.com/PsExec64.exe).

Если "классический" способ выглядел примерно так:  
`PsExec \\user_pc -s cmd /c start /wait \\shared_folder\7z2605-x64.exe /S`  
то в случае с `winget` его расположение сначала нужно найти.

Подключаемся через `PsExec \\user_pc -s powershell` (учтите, что для workgroup также понадобятся [ключи](https://learn.microsoft.com/en-us/sysinternals/downloads/psexec) `-u` и `-p`) и выполняем:  
`$wingetloc = gci "C:\Program Files\WindowsApps\Microsoft.DesktopAppInstaller*" -i winget.exe -r -ea 0 | select -l 1 | % FullName | Split-Path`. 
Далее перейдем в найденную папку `cd $wingetloc` и пробуем `.\winget.exe -v`.

Если все ок, то Вы уже знаете что делать дальше. Если нужно произвести установку для всех юзеров ПК - добавляйте `install --scope machine`.
