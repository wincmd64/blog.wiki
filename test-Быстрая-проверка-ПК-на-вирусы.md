Поступила задача: _быстро_ проверить несколько ПК на подозрительную активность. Ключевое слово - БЫСТРО, анализ аспектов кибербезопасности будет потом, а на сейчас нужно как можно скорее вычислить виновного.  
Нашу задачу усложним тем, что мы ограничены в профессиональных специализированных инструментах и воспользоваться можно лишь подручными средствами - дешево и сердито.

## Средство удаления вредоносных программ
Встроенный сканер. Просто жмем `Win+R` и пишем `mrt`.

## Автономные сканеры

В первую очередь [ESET Online Scanner](https://www.eset.com/ua-ru/home/online-scanner/).

Также, можно посоветовать [Emsisoft Emergency Kit](https://www.emsisoft.com/en/emergency-kit/). Для [консольного варианта](https://www.emsisoft.com/en/commandline-scanner/) у меня даже есть свой [враппер](https://github.com/wincmd64/scripts/blob/main/wrappers/scanner_Q.bat).

## VirusTotal mass scan

[Process Explorer](https://learn.microsoft.com/sysinternals/downloads/process-explorer) - ставим галку в `Options` -> `Check VirusTotal.com`, после чего ВСЕ процессы будут отправлены на проверку. Также, не лишним будет проверить автозагрузку с помощью [Autoruns](https://learn.microsoft.com/sysinternals/downloads/autoruns).  
Прямые ссылки на все продукты Sysinternals: [live.sysinternals.com](https://live.sysinternals.com).

[System Informer 4х](https://systeminformer.com/canary). Кроме VirusTotal, также есть колонка сервиса [hybrid-analysis.com](https://hybrid-analysis.com/).