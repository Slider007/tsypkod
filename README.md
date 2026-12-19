# Цып-код

Программа для маркировки «Честного знака» у продавцов Ozon: заказ кодов, печать этикеток, ввод в оборот, отгрузки FBO и FBS — в одной программе для Windows.

**Сайт:** https://d5dj6ipf9if5pk80k6v5.pzzsjmlr.apigw.yandexcloud.net/ · **Демо в браузере:** https://d5dj6ipf9if5pk80k6v5.pzzsjmlr.apigw.yandexcloud.net/demo/

## Скачать

**[Последняя версия — TsypKod.exe](https://github.com/Slider007/tsypkod/releases/latest/download/TsypKod.exe)** (Windows 10 и 11)

Все версии с датами и описанием изменений — в выпусках, один и тот же файл в двух местах:
- GitHub: https://github.com/Slider007/tsypkod/releases
- SourceCraft (Яндекс, всегда доступен в России): https://sourcecraft.dev/slider007/tsypkod/releases

Версии с пометкой Pre-release — бета.

## Как проверить файл

К каждой версии приложен `TsypKod.exe.sha256.txt` с контрольной суммой SHA-256. Проверка в PowerShell:

```powershell
Get-FileHash .\TsypKod.exe -Algorithm SHA256
```

Сумма должна совпасть с той, что в файле. Программа обновляется сама и устанавливает только обновления, подписанные нашим ключом.

## Что здесь

Этот репозиторий — только для выпусков программы. Исходный код закрыт. Вопросы и сообщения об ошибках — через сайт или Issues на GitHub.
