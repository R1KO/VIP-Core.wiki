# Частые проблемы и их решения

| № | Проблема | Решение |
|---|----------|---------|
|1|`"No groups available"` или `"Нет доступных групп"` при попытке добавления VIP-игрока|Файл **groups.ini** нужно сохранить в кодировке ***UTF-8 (Без BOM)***|
|2|`"No available features"` или `"Нет доступных привилегий"`|Не установлены VIP-модули либо **смотреть пункт 1**|
|3|`"No access"`или `"Нет доступа"`в VIP-меню|Не прописан параметр модуля в группу файле **groups.ini**|
|4|`Native "VIP_RegisterFeature" reported: Feature "Имя модуля" already defined !` в Errors Log|Модуль установлен несколько раз (либо несколько разных версий либо в разных папках)|
|5|`Native "FormatEx" reported: Language phrase "Имя фразы" not found` в Errors Log|Отсутствуют фразы в переводе. Обратите внимание на `"Имя фразы"`и добавьте её в  **vip_modules.phrases.txt**|
|6|VIP-меню ведет себя странно, пропадают пункты, всё смещается.|**Смотрите пункт 5**|
|7|`Native ... reported: Translation string formatted incorrectly - missing at least 2 parameters` в Errors Log|Скачайте последнюю версию ядра и замените свои файлы перевода **vip_core.phrases.txt**, **vip_modules.phrases.txt** на только что скаченные|
|8|`KeyValues Error: RecursiveLoadFromBuffer: got } in key in file addons/sourcemod/data/vip/cfg/groups.ini` в Errors Log|Забыли добавить скобку в файле  **groups.ini** или **смотрите пункт 1** присутствуют и нет ли лишних|
|9|`Native "VIP_SetClientVIP" reported: Invalid group (test_vip)`|Некорректная группа в файле **cfg/vip/vip_test.cfg** укажите свою группу  которая есть в **groups.ini**|
|10|Если всё верно но проблемы остались либо другие проблемы|Проверьте целостность структуры конфигов, все ли кавычки и скобки присутствуют и нет ли лишних.|

## Если вашей проблемы здесь нет вам сюда -> [Баг репорт](http://hlmod.ru/threads/bag-report.28639/)