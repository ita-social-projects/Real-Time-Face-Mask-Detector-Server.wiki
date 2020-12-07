# Допоміжна бібліотека
Для логування використана бібліотека [EasyLogging++ v9.96.7](https://github.com/amrayn/easyloggingpp) <br>
Потрібний _header _з налаштуваннями та _source _файл вставлені у проект з сервером та клієнтом.

# Процес логування
Логування відбувається у папку _C:\ProgramData\RTFMD_Logs._  <br>
> Папка _C:\ProgramData_\ - прихована. 

Налаштування конфігурації можна змінити у папці _RealTimeFaceMaskDetector_\ - для 32-х бітної системи та _RealTimeFaceMaskDetector\x64_\  - для 64-х бітної системи в файлі `LoggerConfiguration.conf`

# Використання логгера
Щоб безпосередньо почати логування достатньо підключити `Logger.h` у відповідний файл та використати один із наступних рівнів логування:

* **LOG_MSG** - логування рівня 1 (повідомлення)
*  **LOG_WARNING** - логування рівня 1 (попередження)
*  **LOG_ERROR** - логування рівня 1 (помилка)
*  **LOG_DEBUG** - логування рівня 2 (дебаг)
*  **LOG_TRACE** - логування рівня 3 (трейс)

Перехід на новий рядок відбувається автоматично.


# Логгер у іншому проекті 
Щоб використовувати логгер в іншому проекті потрібно безпосередньо включити наступні файли в проект: `easylogging++.h`, `Logger.h`, `easylogging++.cpp`,  `Logger.cpp`, та в файлі `Logger.h` вказати шлях до конфігураційного файла.

# Щодо оновлення Бібліотеки
Якщо ви бажаєте оновити версію бібліотеки _EasyLogging_, то перед використанням потрібно визначити наступні макроси у файлі `easylogging++.h` :

> #define ELPP_NO_DEFAULT_LOG_FILE 

> #define ELPP_THREAD_SAFE

> #define ELPP_DEBUG_ERRORS

> #define ELPP_WINSOCK2

> #define ELPP_DISABLE_LOG_FILE_FROM_ARG

> #define ELPP_FORCE_USE_STD_THREAD

> #define WIN32_LEAN_AND_MEAN

