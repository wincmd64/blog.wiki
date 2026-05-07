Восстанавливаем данные из теневой копии.

Представим неприятную ситуацию - нажали ``Shift+Del`` на важном файле или запустили скрипт перепутав папку, а он сделал ``del *.*``. Как быть в такой ситуации? Пробовать восстанавливать через программы вроде ``Recuva`` или "live CD"? Когда-то, во времена HDD это бы могло спасти, но сейчас на SSD - врядли.

Чтобы избежать такого, нужно в окне ``Свойства системы`` (``control.exe sysdm.cpl``) включить на вкладке ``Защита системы`` защиту дисков. Для ``C:`` как правило, хватит и 5% дискового пространства, а для ``D:`` я выделяю 10%. Это же можно с консоли:
```powershell
powershell Enable-Computerrestore -drive 'C:\'
VSSAdmin Resize ShadowStorage /For=C: /On=C: /MaxSize=5%
```
Далее, создаем БАТник, вроде:
```batch
wmic shadowcopy call create Volume='C:\'
wmic shadowcopy call create Volume='D:\'
```
и закидываем его в планировщик: ``schtasks /create /tn "Nightly_ShadowCopy" /tr "X:\path\make_shadows.bat" /sc daily /st 02:00 /rl highest /f``

Теперь, если случайно и удалите что-то, то программами вроде [ShadowCopyView](https://www.nirsoft.net/utils/shadow_copy_view.html) легко вернуть нужное. Конечно, это не заменяет резервное копирование, это больше про "версионность" или "защита от дурака".