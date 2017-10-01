# Настройка

 > Во всех конфигах поддерживаются комментарии `// Комментарий`

- Путь: `addons/sourcemod/data/vip/cfg/`
    Файлы:
    - `groups.ini` - Файл с VIP-группами.
    Содержимое:
    ```
    "VIP_GROUPS"
    {
    	"Gold" // Группа с именем Gold
    	{
    		// Параметры
    	}
    
    	"Silver" // Группа с именем Silver
    	{
    		// Параметры
    	}
    }
    ```
    Вы можете создавать любое количество групп.
    > Имя группы должно состоять **только из символов**: `a-z`, `A-Z`, `а-я`, `А-Я`, `0-9`, `_` и пробелов.
    
    Подробнее о **параметрах** написано здесь -> [[VIP] Modules](https://github.com/R1KO/VIP-Core/wiki/[VIP-Modules]-Установка)
    - `times.ini` - Файл настройки времени для админ-меню.
    - `sort_menu.ini` - Файл сортировки пунктов в VIP-меню.
    Вписываете в нужном порядке уникальные имена функций и подменю.
    Пример:
    ```
    HP
    Armor
    Money
    Speed
    ```
    Всё что не вписано в данный файл будет идти поле отсортированых пунктов в случайном порядке (на самом деле в порядке загрузки модулей).
    - `info.ini` - Файл настройки информационных сообщений для VIP-игроков
    Файл обабатывает 4 события:
        - **"connect_info_time"** - Сообщение для VIP-игрока при входе на сервер для тех, у кого вип на время
        - **"connect_info_perm"** - Сообщение для VIP-игрока при входе на сервер для тех, у кого вип навсегда
        - **"no_access_info"** - Сообщение для игрока об остутствии VIP-статуса
        - **"expired_info"** - Сообщение для игрока об истечении VIP-статуса
    
- Путь: `addons/sourcemod/data/vip/modules/`
    Файлы:
    - `downloadlist.txt` - Файл со списком файлов для загрузки клиентам.
    Можно указывать как полный путь к файлу, так и просто директорию.
    Пример:
    ```
    // Полные пути к файлам
    models/hangover/hats/ushanka/ushanka.dx80.vtx
    models/hangover/hats/ushanka/ushanka.dx90.vtx
    models/hangover/hats/ushanka/ushanka.mdl
    models/hangover/hats/ushanka/ushanka.sw.vtx
    models/hangover/hats/ushanka/ushanka.vvd
    
    particles/random_stuff.pcf
    
    // Путь к директории
    materials/hangover/hats/
    models/shop/
    ```
    - `Конфиги модулей` - Файлы настройки модулей. Прилагаются в архиве к модулю. Могут отсутствовать.
    Пример: `trails.ini`, `aura_colors.ini`, `auto_buy.ini`, `chat_config.ini`, `skins.txt`, ...

- Путь: `addons/sourcemod/data/sqlite/`
    Файлы:
    - `vip.sq3` - Файл локальной базы данных VIP. Создается при первом запуске с использованием **SQLite** базы.
    - `vip_*.sq3` - Файлы локальных баз данных VIP модулей.
    Пример: `vip_test.sq3`, `vip_keys.sq3`, ...

- Путь: `addons/sourcemod/plugins/vip/`
    Файлы:
    - `VIP_Core.smx` - Основной плагин-ядро VIP-плаигина.
    - `VIP_*.smx` - Модули VIP-плагина (название может отличаться).
    Пример: `VIP_Skins.smx`, `VIP_AutoBuy_1.0.smx`, ...

- Путь: `addons/sourcemod/scripting/include/`
    Файлы:
    - `vip_core.inc` - Библиотека плагина. Нужна для компиляции.

- Путь: `addons/sourcemod/translations/`
    Файлы:
    - `vip_core.phrases.txt` - Файл перевода ядра.
    - `vip_modules.phrases.txt` - Файл перевода имен функций модулей.
    - `vip_*.phrases.txt` - Файлы переводов модулей.
    Пример: `vip_chat.phrases.txt`, `vip_auto_buy.phrases.txt`, `vip_gloves.phrases.txt`, `vip_skins.phrases.txt`, ...

- Путь: `cfg/vip/`
    Файлы:
    - `VIP_Core.cfg` - Файл с настройками ядра. Генерируется автоматически при первом запуске плагина.
Файлы с настройками модулей.