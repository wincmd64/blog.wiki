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
	По умолчанию > Оформление > Прозрачность [95%]
        По умолчанию > Расширенная > Изменения положения курсора щелчками мыши [ON]
	Powershell > Оформление > Цветовая схема [Campbell Powershell]
	Ком.строка > Оформление > Цветовая схема [One Half Dark]
```

Более детально можно настроить и через файл `settings.json` (Ctrl+Shift+,). К примеру, чтобы задать цвета вкладок по-умолчанию ищем в файле раздел `"profiles"` и далее `"list"`. Для powershell я добавил `"tabColor": "#4682B4"`, а для CMD `"tabColor": "#A9A9A9"`.

### Авто-завершения команд
Это довольно удобная возможность упрощающая рутинный ввод команд.  
Для **CMD** установим `winget install clink`, который кроме авто-завершения добавит еще ряд [полезностей](https://github.com/chrisant996/clink?tab=readme-ov-file#feature-highlights).  
Для **PowerShell** (расширенное) авто-завершение по **Tab** можно добавить создав файл профиля (если еще не делали) командой `New-Item -Path $PROFILE -Type File -Force`. Далее, командой `notepad $PROFILE` открываем файл `PowerShell_profile.ps1` и добавляем строку: `Set-PSReadlineKeyHandler -Key Tab -Function MenuComplete`. Перезапускам консоль и можно пользоваться. Если ругается, то понадобится также выполнить:  
`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`.

## CLI из WinGet
Теперь, давайте посмотрим, что еще полезного можно добавить из winget.

`winget install gerardog.gsudo` - то самое **sudo** для Windows 10 (для Windows 11 24H2 есть из коробки: `sudo config --enable normal`).

`winget install Ookla.Speedtest.CLI` - пишем **speedtest** в консоли и узнаем скорость нашего Интернет соединения.

