# Цель и область применения
В этом документе представлен всесторонний обзор WebKumir4, образовательной веб-платформы, разработанной для обучения и проведения соревнований с использованием языка программирования КуМир. WebKumir4 представляет собой комплексную систему управления обучением, сочетающую в себе среды визуального программирования, автоматизированное тестирование, управление турнирами и многопользовательскую поддержку.

В этом обзоре рассматриваются методы развертывания, архитектура платформы, основные компоненты и ключевые возможности. Подробные процедуры установки см. в разделе «Установка и развертывание». Информация о системе аутентификации представлена ​​в разделе «Система аутентификации пользователей». Подробности эксплуатации, включая управление проектами и настройку, см. в разделе «Системные операции».

# Методы развертывания и доступа
WebKumir4 предоставляет гибкие возможности развертывания для адаптации к различным техническим средам и предпочтениям пользователей:

Метод | Платформа | Команда/Процесс
-- | -- | --
Windows | Окна | Выполнить `AUTORUN.bat`
Unix | Linux/macOS | Выполнить `UNIX_AUTORUN`
Прямой Node.js | Любой с Node.js | `node launcher_v2.js`
Docker-контейнер | С поддержкой Docker | `docker build -t web-kumir . && docker run -d -p 80:80 -v data:/app/project web-kumir`

# Файлы конфигураций и сохранений
### Структура settings.json
```
{
	"project": {
		"port": 80,
		"admin_login": "admin",
		"admin_password": "test"
	},
	"$project2": {
		"port": 81,
		"admin_login": "admin",
		"admin_password": "test"
	},
	"$project2": {
		"port": 80,
		"admin_login": "admin",
		"admin_password": "local"
	},
	"$WebKumirFiles": {
		"port": 80,
		"admin_login": "admin",
		"admin_password": "local"
	},
	"$log_file": "logs.txt"
}
```
В файле перечисляются все проекты и настройки для их запуска. Поля с $ в начале ключа игнорируются

Обязательные поля:
- port - порт который будет прослушивается веб приложением
- admin_login - логин администратора
- admin_password - пароль администратора

### all_data.json
Файл который содержит данные которые идейно должны изменятся достаточно часто - данные пользователей (координаты, посылки, ...), список турниров

### static_data.json
Файл который содержит данные которые идейно должны изменятся редко - права доступа, проекты, тесты, ...

### *_backup.json
Файлы созданные с целью резервного восстановления в случае непредвиденного завершения программы на этапе записи в файл конфигураций

# Архитектура платформы

```mermaid
graph TB
    subgraph "Entry Points"
        AUTORUN_bat["AUTORUN.bat"]
        UNIX_AUTORUN["UNIX_AUTORUN"]
        DockerContainer["Docker Container"]
        NodeDirect["node launcher_v2.js"]
    end
    
    subgraph "Core System"
        launcher_v2["launcher_v2.js"]
    end
    
    subgraph "Project"
        index_js["index.js"]
        subgraph "Frontend Layer"
            subgraph "public_server"
                api_js["api.js"]
            end
                
            htmls["*.html"]
            kumir_js["kumir.js"]
            jss["*.js"]
        end
        
        subgraph "Data Layer"
            all_data_json["all_data.json"]
            static_data_json["static_data.json"]
        end
    end
    
    AUTORUN_bat --> launcher_v2
    UNIX_AUTORUN --> launcher_v2
    DockerContainer --> launcher_v2
    NodeDirect --> launcher_v2
    
    launcher_v2 ---> index_js

    all_data_json <--> index_js
    static_data_json <--> index_js
    
    index_js --> api_js
    api_js --> kumir_js

    htmls --> index_js
    jss --> index_js
    kumir_js --> index_js
    
```

# Поток данных

```mermaid
sequenceDiagram
    participant launcher_v2 as launcher_v2.js
    participant User as User Browser
    participant index_js as index.js
    participant api_js as api.js
    participant kumir_js as kumir.js
    participant all_data as all_data.json
    participant static_data as static_data.json
    participant some_front_file as some_front_file.html

    Note over launcher_v2, some_front_file: Инициализация
    launcher_v2->>index_js: Создание Worker
    all_data->>index_js: Инициализация данных
    static_data->>index_js: Инициализация данных
    index_js->>api_js: Инициализация Api
    api_js->>kumir_js: Загрузка kumir.js для тестирования

    Note over launcher_v2, some_front_file: Загрузка файлов
    User->>index_js: HTTP запрос
    index_js->>some_front_file: Чтение файла
    some_front_file->>index_js: Чтение файла
    index_js->>User: HTTP ответ

    Note over launcher_v2, some_front_file: API запрос по WebSocket (Тестирование программы)
    User->>index_js: WebSocket запрос {req:"send_program",data:...}
    index_js->>api_js: Запуск API
    api_js->>kumir_js: Исполнение программы на тестах
    kumir_js->>api_js: Результат
    Note over api_js, api_js: регистрация изменений в all_data
    api_js->>index_js: 'OK'
    index_js->>User: WebSocket ответ

    Note over launcher_v2, some_front_file: Сохранение all_data в all_data.json (каждые 30 секунд или при завершении)
    Note over index_js, index_js: Произошли ли изменения в all_data?
    index_js->>all_data: Сохранение в файл нового json
    Note over index_js, index_js: Произошли ли изменения в static_data?
    index_js->>static_data: Сохранение в файл нового json

    Note over launcher_v2, some_front_file: API запрос по HTTP
    User->>index_js: HTTP POST запрос {req:"is_registration_enabled"}
    index_js->>api_js: Запуск API
    api_js->>index_js: true
    index_js->>User: HTTP ответ
```
