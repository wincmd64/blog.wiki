**Pre-configured Total Commander `x64` based on [11.55](https://www.ghisler.com/download.htm) version**. See [screenshot](https://i.ibb.co/cKSbZ6xF/tc.gif).

🔔 Check updates at [t.me/wincmd64](https://t.me/wincmd64)

💾 DOWNLOAD: [mega.nz](https://mega.nz/folder/gNkjCZKK#cDXs5yVmS_NCDrWMmlfemA) | [upload.ee](https://www.upload.ee/files/18255307/totalcmd_1155_wincmd64pack.exe.html) (58 mb)

### Contents

#### Plugins
  
| name | version | packer| FS | lister | content |
| :--- | ---: | :---: | :---: | :---: | :---: |
| Total7zip [24.09](https://www.7-zip.org) | [0.8.5.6](https://totalcmd.net/plugring/Total7zip.html) | WCX |  | WLX | WDX |
| TCTorrent | [2.1.4](https://totalcmd.net/plugring/tctorrent.html) | WCX |  | WLX |  |
| DiskDir Extended | [1.68](https://totalcmd.net/plugring/diskdir_extended.html) | WCX | | | |
| Registry | [5.2](https://totalcmd.net/plugring/registry.html) |  | WFX |  |  |
| CertView | [2.9.2](https://totalcmd.net/plugring/CertView.html) |  |  | WLX |  |
| Code Viewer | [1.7](https://totalcmd.net/plugring/CodeViewer.html) |  |  | WLX |  |
| csvtab | [1.0.7](https://totalcmd.net/plugring/csvtab.html) |  |  | WLX |  |
| Imagine | [2.0.1](https://www.nyam.pe.kr/dev/imagine/#download) | WCX |  | WLX | WDX |
| ICLView | [25.03.23](https://totalcmd.net/plugring/iclview.html) |  |  | WLX |  |
| sqlite | [1.1.4](https://totalcmd.net/plugring/sqlite-wlx.html) |  |  | WLX |  |
| PE Viewer | [3.0.17.5](https://totalcmd.net/plugring/PEViewer3.html) |  |  | WLX |  |
| TCSumatraPDF | [1.16](https://totalcmd.net/plugring/wlx_TCSumatraPDF.html) |  |  | WLX |  |
| Markdown Viewer | [2.5](https://totalcmd.net/plugring/markdownviewer.html) |  |  | WLX |  |
| EMLView | [1.2.7.3](https://totalcmd.net/plugring/eml_view.html) |  |  | WLX |  |
| Autorun | [2.2.19 β](https://total.darkhost.ru/wiki/doku.php?id=en:autorun) |  |  |  | WDX |
| TCMediaInfo | [1.1](https://totalcmd.net/plugring/tcmediainfo.html) |  |  | WLX | WDX |
| Permissions | [1.11](https://totalcmd.net/plugring/permissions.html) |  |  |  | WDX |
| EmptyCheck | [1.0](https://totalcmd.net/plugring/emptycheck.html) |  |  |  | WDX |
| TrID_Identifier | [1.0](https://totalcmd.net/plugring/trid_identifier.html) |  |  |  | WDX |
| Unicode/Locked Test | [1.2.3](http://totalcmd.net/plugring/UnicodeTest.html) |  |  |  | WDX |
| EncInfo | [1.2.1](https://totalcmd.net/plugring/EncInfo.html) |  |  |  | WDX |
| xPDFSearch | [1.45](https://github.com/tgotic/xPDFSearch) |  |  |  | WDX |

#### Utils

| name | version | description |
| :---  | ---: | :--- |
| AkelPad | [4.9.9](https://akelpad.sourceforge.net/ru/download.php) | Default F4-editor with additional plugins |
| Rar CLI| [7.12](https://www.rarlab.com/download.htm) | Ability to pack and modify .rar archives |
| WinMerge | [2.16.48](https://github.com/WinMerge/winmerge/releases/) | Press `Alt+C` to compare 2 selected files |
| IrfanView | [4.70](https://www.irfanview.com/main_history.htm) | Image viewer. Internally associated, run by Enter or double-click |
| MPC-HC | [2.4.2](https://github.com/clsid2/mpc-hc/releases) | Video player. Internally associated, run by Enter or double-click |
| 1by1 `x32` | [2.11](https://mpesch3.de/1by1.html) | Audio player. Opens in the current directory. |
| NirCmd | [2.87](https://www.nirsoft.net/utils/nircmd.html) | Used in various buttons and commands |

#### Config

<details>
  <summary>Hotkey list</summary>

| key | action |
| :---  | :--- |
| Esc | Clear cmd line or Reread source (Autorun plugin) |
| F2 ❕ | Rename files in the same directory |
| F9 ❕ | Unpack files to current dir |
| F10 ❕ | Unpack files to subdir |
| F11  | Copy filenames to clipboard |
| F12 | Copy names with full path |
| Shift+F2 ❕ | Compare dirs with subdirs |
| Alt+1..4 | Switch to drive C: ... F: |
| Alt+A | Change attributes |
| Alt+P | Conf: Color |
| Alt+С | File comparison with WinMerge |
| Ctrl+H | Turn hidden/system files on and off |
| Ctrl+~ | Open Terminal (cmd) |
| Ctrl+Shift+~ | Open Terminal (cmd as admin) |
| Alt+~ | Open Terminal (PowerShell) |
| Ctrl+Alt+Shift+Enter | Run as admin file under cursor |
| Ctrl+Alt+Shift+7 | Pack to 7z selected items |
| Ctrl+Alt+Shift+Z | Pack to zip selected items |

❕ default behavior was changed

</details>

<details>
  <summary>Actions with Autorun plugin</summary>

| control | action | key | modifier |
| :---  | :--- | :--- | :--- |
| file window | folders - open in a new tab | wheel |  |
| file window | files - view in Lister | wheel |  |
| file window | empty space - directory hotlist | wheel |  |
| file window | .exe .bat .cmd .lnk - run as admin | wheel |  |
| file window | .ps1 - PowerShell menu | wheel |  |
| buttonbar | load Default \ User.bar | wheel |  |
| active path panel | cd Downloads | wheel |  |
| active path panel | cd Desktop | wheel | shift |
| key bar (Delete) | cd Recycle bin | wheel |  |
| key bar (Exit) | restart TotalCmd | RMB |  |
| key bar (Exit) | restart TotalCmd as admin | RMB | shift |

</details>

### FAQ

<details>
  <summary>Title says "NOT REGISTERED" ?</summary>

Yes, it's true. TotalCmd itself is not patched and does not contain a .key file.

А registered program VS unregistered have only ONE difference - a nag-screen at startup. Special sub-plugin hide it. The ability to use license keys is retained. If you purchased the program, place the .key file in the root of TotalCmd and use the it legally.

</details>

<details>
  <summary>The icons are too small!</summary>

For a standard 15-inch laptop I sugest change `Icon size` value in `Configuration > Options > Icons` from `16x16` to `24x24`. Also change button bar appearence size from 24 to 32 and `small icons` value from 16 to 24.

</details>

### Tips 💡

<details>
  <summary>Adding config files to Autorun wdx-plugin</summary>

In `.\Total Commander 64\Plugins\Autorun\autorun.cfg` file you can uncomment lines starting with `Pragma Include` to add additional functionality for you needs:
```ini
# Lister size\pos = TotalCmd window
# Pragma Include Lister.aucfg

# (Date - CPU usage - Mem - Net speed) in TotalCmd window title
# Pragma Include ClockTC.aucfg
```
</details>

<details>
  <summary>Using aliases</summary>

In TotalCmd command line alias `#` and `$` can be used ( `*#` \ `*$` as admin). Examples:  
`# del *unin* TcUsbRun.exe CGLPT64.SYS TOTALCMD64.EXE.MANIFEST KEYBOARD.TXT`  
`$ .\pass.ps1 10`

</details>

<details>
  <summary>Lite version</summary>

For those users who do not need third-party plugins and utilities, there is a special version based on [wincmd.ini](https://gist.github.com/wincmd64/045612b82a03c79633fa21b6b2987fb4) only. The script below will automatically download the latest TotalCmd x64 and apply the portable config.
```batch
@echo off & echo. & echo  Download latest TotalCmd x64 and apply portable config? & echo. & pause
SET __COMPAT_LAYER=RunAsInvoker
for /f tokens^=1-3^ delims^=^" %%i in ('curl.exe --ssl-no-revoke -s "https://www.ghisler.com/download.htm" ^| FINDSTR /IRC:"href=.*tcmd[0-9]*x64\.exe"') do (
  if not exist "%%~nxj" curl.exe --ssl-no-revoke "%%j" -OR#
  if exist "%%~nxj" (start /wait "" "%%~nxj" /I0".\"RSHG0 "%~dp0totalcmd") else (color 4 & echo. & echo  Something is wrong. & echo. & pause & exit)
  del "%%~nxj"
)
curl.exe --ssl-no-revoke -s -L "https://gist.githubusercontent.com/wincmd64/045612b82a03c79633fa21b6b2987fb4/raw/20a78c67a0b7cbe0f7c5b062fb4c04aa667c4b57/wincmd.ini" -o "%~dp0totalcmd\wincmd.ini"
if errorlevel 1 (color 4 & echo. & echo  Something is wrong. & echo. & pause & exit)
color 27 & echo. & echo  Run 'Total Commander 64 bit' link from Desktop & echo. & pause
```

</details>