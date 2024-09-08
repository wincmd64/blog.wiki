В этой заметки я делюсь своим методом настройки Терминала для комфортной работы.

![wt2](https://github.com/user-attachments/assets/0897e65c-2f46-4241-bfec-4072057fe291)

## Установка и настройка
Терминал уже установлен по-умолчанию в Windows 11, а для "десятки" добавим с помощью [winget](https://github.com/wincmd64/blog/wiki/WinGet-и-Ко):

`winget install Microsoft.WindowsTerminal`

Далее, установим популярные шрифты [Nerd Fonts](https://www.nerdfonts.com): `winget install DEVCOM.JetBrainsMonoNerdFont`.

Приведу также и свои настройки. Для их применения нужно открыть окно `Параметры` (Ctrl+,):
```
Запуск
	Профиль по умолчанию [Ком.строка]
	Поведение нового экземпляра [Присоединиться к последнему использованному окну]
	Размер для запуска [Строки: 40]
	Параметры запуска > По центру при запуске [ON]
Взаимодействие
	Предупреждать при закрытии нескольких вкладок [OFF]
Профили
        По умолчанию > Оформление > Начертание шрифта [JetBrainsMono Nerd Font]
	По умолчанию > Оформление > Прозрачность [90%]
        По умолчанию > Расширенная > Изменения положения курсора щелчками мыши [ON]
	Powershell > Оформление > Цветовая схема [Campbell Powershell]
	Ком.строка > Оформление > Цветовая схема [One Half Dark]
```

Более детально можно настроить и через файл `settings.json` (Ctrl+Shift+,). К примеру, чтобы задать цвета вкладок по-умолчанию ищем в файле раздел `"profiles"` и далее `"list"`. Для powershell я добавил `"tabColor": "#4682B4"`, а для CMD `"tabColor": "#A9A9A9"`.

### Clink
Теперь расширим возможности ком.строки установкой [Clink](https://github.com/chrisant996/clink): `winget install clink`. Делается это, в первую очередь, ради возможности авто-завершения команд, хотя и других полезных плюх тоже добавит (можно заодно и [Flex prompt](https://github.com/chrisant996/clink-flex-prompt) подкинуть). Также, я сразу подключаю свой файл с макросами для [doskey](https://ss64.com/nt/doskey.html). Для этого, создаем файл `%LOCALAPPDATA%\clink\clink_start.cmd`. У меня он выглядит так:
<details>
  <summary>clink_start.cmd</summary>

```batch
@echo off
:: winget
DOSKEY ws=winget search $*
DOSKEY wi=winget install $*
DOSKEY wu=winget update $*
:: builtin 
DOSKEY 2ip=curl 2ip.ua
DOSKEY pg=ping google.com -t
DOSKEY ie=start "" mshta.exe vbscript:Execute("CreateObject(""""InternetExplorer.Application"""").Visible=true:Window.Close")
DOSKEY ps=For %%G in ("%path:;=" "%") do @echo:%%~G
:: === EXT ===
:: add %path% -- https://ss64.com/links/windows.html#kits
DOSKEY p+=pathman /au "%cd%"
:: https://github.com/wincmd64/blog/wiki/TotalCmd
DOSKEY tc=TOTALCMD64.EXE /O /T "%cd%"
:: winget install fastfetch
DOSKEY ff=fastfetch $*
:: https://github.com/chrisant996/dirx
DOSKEY d=dirx -oge -A -Z --icons=auto --hyperlinks
:: https://www.terabyteunlimited.com/ru/howto/tbwinpe_tutorial/
DOSKEY boot=TBWinPE.exe /bootwim boot.wim
```
</details>

Думаю, большинство макросов в особом пояснении не нуждаются. Для макроса `tc` (передача текущего пути в новую вкладку TotalCmd) понятно, что `TOTALCMD64.EXE` должен находиться в `%PATH%` (про это поговорим далее). Кто не хочет прыгать между консолью и GUI можно передавать через [FAR](https://github.com/FarGroup/FarManager): `far .`

### PowerShell

Авто-завершение по **Tab** можно добавить и для PowerShell. Для этого, понадобится создать файл профиля (если еще не делали) командой `New-Item -Path $PROFILE -Type File -Force`. Далее, командой `notepad $PROFILE` открываем файл `PowerShell_profile.ps1` и добавляем строку:

`Set-PSReadlineKeyHandler -Key Tab -Function MenuComplete`

Перезапускам консоль и можно пользоваться. Если ругается, то понадобится также выполнить (от админа): `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`.

## CLI из WinGet
Теперь, давайте посмотрим, что еще полезного можно добавить из winget.

`winget install gerardog.gsudo` - то самое **sudo** для Windows.

`winget install Ookla.Speedtest.CLI` - пишем **speedtest** в консоли и узнаем скорость нашего Интернет соединения.

### Fastfetch
`winget install fastfetch` - утилита [Fastfetch](https://github.com/fastfetch-cli/fastfetch) позволяет получить основную системную информацию прямо из консоли. Одна из сильных сторон - гибкая кастомизация. К примеру, командой `fastfetch -c all.jsonc` можно посмотреть все [поддерживаемые модули](https://github.com/fastfetch-cli/fastfetch/wiki/Support+Status#available-modules). А с помощью `fastfetch -s <module> --format json` вывести все варианты по конкретному модулю. Еще детальнее можно настроить и формат вывода: `fastfetch -h <module>-format`.

Вооружившись этой информацией мы теперь можем настроить свой шаблон по-умолчанию. Генерируем конфиг командой `fastfetch --gen-config`. Далее, [правим](https://github.com/fastfetch-cli/fastfetch/wiki/Configuration) его под свои задачи. У меня получилось примерно так:
<details>
  <summary>config.jsonc</summary>

```json
{
  "$schema": "https://github.com/fastfetch-cli/fastfetch/raw/dev/doc/json_schema.json",
  "logo": {
        "source": "windows"
  },
  "modules": [
  "title",
  "break",
  "os",
  {
    "type": "kernel",
    "format": "{5}"
  },
  "uptime",
  "break",
  {
    "type": "bios",
    "key": "PC",
    "format": "{vendor}, {type}"
  },
  "CPU",
  "GPU",
  "PhysicalMemory",
  "PhysicalDisk",
  "BluetoothRadio",
  "break",
  "LocalIp",
  "PublicIp",
  "dns"
  ]
}
```
</details>

С помощью Fastfetch мы можем также смотреть х-ки ПК в локальной сети. К примеру, расшарив папку `%localappdata%\Microsoft\WinGet\Packages\` с `fastfetch.exe` и добавив `PsExec` делаем что то вроде: `psexec -s \\%HostName% \\path\to\fastfetch.exe`

## %PATH%

Утилиты установленные с помощью `winget` попадают в `%PATH%` автоматически. Ну а как быть с программами которых нет в репозитории (либо если целесообразнее держать часть в портативном / установленном виде)? Для этого нам нужно добавить путь(и) к `.exe` в спец. переменную. Чтобы посмотреть все пользовательские пути в `%PATH%` выполните команду `rundll32.exe sysdm.cpl,EditEnvironmentVariables`. Быстро добавить нужную папку туда удобно через `pathman` (из [Win2003 resource Kit](https://ss64.com/links/windows.html#kits)).