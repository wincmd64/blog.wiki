По состоянию на октябрь 2026 года [актуальными](https://en.wikipedia.org/wiki/Microsoft_Office#History_of_releases) являются два варианта установки: классический Office **2024** и сервис Microsoft **365**.

👉 Скачать оригинальный установщик нужной версии (и активировать одной волшебной командой, если что) можно на сайте [massgrave.dev](https://massgrave.dev/office_c2r_links#english-en-us).

На этом можно было бы и закончить, но для полной картины расскажу про удобный способ установки через [Office Deployment Tool](https://learn.microsoft.com/microsoft-365-apps/deploy/overview-office-deployment-tool). Это [exe-шник](https://officecdn.microsoft.com/pr/wsus/setup.exe) размером всего ~7 МБ, которому "подсовывается" XML-файл. Сам конфиг легко генерируется на [config.office.com](https://config.office.com/deploymentsettings). Удобство в том, что можно тонко настроить состав пакета и держать разные преднастроенные XML под конкретные задачи.  
После запуска команды (от админа) `setup.exe /configure my.xml` начнется онлайн-установка по вашему сценарию.

И это тоже можно автоматизировать до пары кликов 😎  
В моем [officeDL.bat](https://github.com/wincmd64/scripts/blob/main/wrappers/OfficeDeploymentTool.bat) `setup.exe` загружается автоматом и применяет Ваш XML. Если своего конфига нет, скрипт предложит воспользоваться встроенным.