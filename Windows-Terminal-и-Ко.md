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
        По умолчанию > Оформление > Размер шрифта [11]
	По умолчанию > Оформление > Прозрачность [80%]
	По умолчанию > Оформление > Включить акриловый материал [ON]
        По умолчанию > Расширенная > Изменения положения курсора щелчками мыши [ON]
	Powershell > Оформление > Цветовая схема [Campbell Powershell]
	Ком.строка > Оформление > Цветовая схема [One Half Dark]
```

Более детально можно настроить и через файл `settings.json` (Ctrl+Shift+,). К примеру, чтобы задать цвета вкладок по-умолчанию ищем в файле раздел `"profiles"` и далее `"list"`. Для powershell я добавил `"tabColor": "#4682B4"`, а для CMD `"tabColor": "#A9A9A9"`.

### CMD
Начнем с подключения файла макросов [doskey](https://ss64.com/nt/doskey.html). У меня он выглядит примерно так: [doskey.cmd](https://gist.github.com/wincmd64/d3b1b4e9cb5d7cfcffceda3a1fe4b42b). Традиционно, это делается командой:  
`reg add "HKCU\Software\Microsoft\Command Processor" /v Autorun /d "doskey.cmd" /f`.  
Но можно поступить иначе, расширив возможности ком.строки установкой [Clink](https://github.com/chrisant996/clink): `winget install clink`. Делается это, в первую очередь, ради возможности авто-завершения команд, хотя и других полезных плюх тоже добавит (можно заодно и [Flex prompt](https://github.com/chrisant996/clink-flex-prompt) подкинуть). В таком случае, правка реестра не требуется, а doskey-файл создадим в `%LOCALAPPDATA%\clink\clink_start.cmd`.

Думаю, большинство макросов в особом пояснении не нуждаются. Для макроса `tc` (передача текущего пути в новую вкладку TotalCmd) понятно, что `TOTALCMD64.EXE` должен находиться в `%PATH%` (про это поговорим далее). Кто не хочет прыгать между консолью и GUI можно передавать через [FAR](https://github.com/FarGroup/FarManager): `far .`

### PowerShell
Авто-завершение по **Tab** можно добавить и для PowerShell. Для этого, понадобится создать файл профиля (если еще не делали) командой `New-Item -Path $PROFILE -Type File -Force`. Далее, командой `notepad $PROFILE` открываем файл `PowerShell_profile.ps1` и добавляем строку: `Set-PSReadlineKeyHandler -Key Tab -Function MenuComplete`

Перезапускам консоль и можно пользоваться. Если ругается, то понадобится также выполнить:  
`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`.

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
  {
  "type": "version",
  "key": "fastfetch",
  "keyColor": "red",
  "format": "{version}"
  },
  {
  "type": "title",
  "key": "Host",
  "format": "{2}, {1}",
  "keyColor": "green"
  },
  {
    "type": "os",
    "keyColor": "green"
  },
  {
    "type": "kernel",
    "format": "{5}",
    "keyColor": "green"
  },
  {
    "type": "uptime",
    "keyColor": "green"
  },
  {
    "type": "bios",
    "key": "BIOS",
    "format": "{type}, {vendor}"
  },
  "TPM",
  "CPU",
  "GPU",
  "PhysicalMemory",
  {
    "type": "PhysicalDisk",
    "temp": true
  },
  {
    "type": "BluetoothRadio",
    "keyColor": "cyan"
  },
  {
    "type": "Display",
    "keyColor": "cyan"
  },
  {
    "type": "LocalIp",
    "keyColor": "yellow"
  },
  {
    "type": "dns",
    "keyColor": "yellow"
  },
  {
    "type": "PublicIp",
    "keyColor": "yellow"
  }
  ]
}
```
</details>

С помощью Fastfetch мы можем также смотреть х-ки ПК в локальной сети. К примеру, расшарив папку `%localappdata%\Microsoft\WinGet\Packages\` с `fastfetch.exe` и добавив `PsExec` делаем что то вроде: `psexec -s \\%HostName% \\path\to\fastfetch.exe`

## %PATH%

Утилиты установленные с помощью `winget` попадают в `%PATH%` автоматически. Ну а как быть с программами которых нет в репозитории (либо если целесообразнее держать часть в портативном / установленном виде)? Для этого нам нужно добавить путь(и) к `.exe` в спец. переменную. Чтобы посмотреть все пользовательские пути в `%PATH%` выполните команду `rundll32.exe sysdm.cpl,EditEnvironmentVariables`. Быстро добавить нужную папку туда удобно через `pathman` (из [Win2003 resource Kit](https://ss64.com/links/windows.html#kits)).