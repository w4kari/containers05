# Лабораторная работа №5: Запуск сайта в контейнере `Бурцева Дарья, IA2403`

## Цель работы

Подготовить образ контейнера для запуска веб-сайта на базе **Apache HTTP Server + PHP + MariaDB**, а также установить и проверить работоспособность сайта **WordPress** в контейнере Docker.

---

## Задание

Создать `Dockerfile` для сборки образа контейнера, который содержит:

- Apache HTTP Server;
- PHP с модулем `mod_php`;
- MariaDB;
- сайт WordPress.

База данных MariaDB должна храниться в монтируемом томе.  
Сервер должен быть доступен с хоста. В ходе выполнения использовалось пробрасывание порта контейнера `80` на порт хоста (`80` или `8000` в зависимости от команды запуска).

---

## Ход выполнения работы

### 1. Подготовка структуры проекта

В папке проекта `containers05` были созданы директории:

`files/apache2` - для конфигурации Apache  
`files/php` - для конфигурации PHP  
`files/mariadb` - для конфигурации MariaDB  
`files/supervisor` - для конфигурации Supervisor

---

### 2. Создание базового Dockerfile

Был создан начальный `Dockerfile` со следующим содержимым:

```
# create from debian image
FROM debian:latest

# install apache2, php, mod_php for apache2, php-mysql and mariadb
RUN apt-get update && \
    apt-get install -y apache2 php libapache2-mod-php php-mysql mariadb-server && \
    apt-get clean
```

После этого был собран образ:

![](images/образ1.png)


И запущен контейнер:

![](images/запуск%20контейнера.png)

---

### 3. Извлечение конфигурационных файлов

Из контейнера были скопированы конфигурационные файлы:

![](images/docker%20cp.png)

С копированием файла php произошла ошибка, так как версия в команде не совпадает с версией в образе. Версия в комнаде заменена на 8.4 и команда успешно выполнена.

![](images/docker%20cp%201.png)

После копирования было проверено наличие файлов в каталоге `files/`.

![](images/apache2.png)
![](images/php.png)
![](images/mariadb.png)

Затем контейнер был остановлен и удалён:

![](images/docker%20stop.png)

![](images/docker%20rm%201.png)

---

### 4. Настройка конфигурации Apache

В файле `files/apache2/000-default.conf` были внесены изменения:

* строка

```
#ServerName www.example.com
```

заменена на

![](images/000-default.png)

* строка

```
ServerAdmin webmaster@localhost
```

заменена на 

```
личную почту
```


* после строки

```
DocumentRoot /var/www/html
```

добавлена строка

```
DirectoryIndex index.php index.html
```

![](images/000-default%20.png)

В конец файла `files/apache2/apache2.conf` была добавлена строка:


![](images/apache2.conf%20.png)

---

### 5. Настройка конфигурации PHP

В файле `files/php/php.ini` были изменены параметры:

```
error_log = /var/log/php_errors.log
```

![](images/memory_limit.png)
![](images/upload_max_filesize.png)
![](images/post_max_size.png)
![](images/max_execution_time.png)

Эти параметры нужны для корректной работы WordPress и загрузки файлов через веб-интерфейс.

---

### 6. Настройка конфигурации MariaDB

В файле `files/mariadb/50-server.cnf` была раскомментирована строка:

![](images/log_error.png)

Это позволяет сохранять ошибки MariaDB в лог-файл.

---

### 7. Создание конфигурации Supervisor

Для одновременного запуска Apache и MariaDB был создан файл `files/supervisor/supervisord.conf`:

![](images/supervisord.png)

---

### 8. Итоговый Dockerfile

После всех изменений итоговый `Dockerfile` был дополнен следующим образом:

![](images/dockerfile.png)
![](images/mysqld.png)

---

### 9. Сборка и запуск контейнера

Образ был собран командой:

![](images/образ2.png)

Контейнер был запущен командой:

![](images/запуск%20контейнера1.png)

---

### 10. Проверка наличия WordPress

Внутри контейнера было проверено наличие файлов WordPress:

```
docker exec -it apache2-php-mariadb bash
ls -la /var/www/html
```

В каталоге `/var/www/html` присутствуют файлы и папки WordPress:

![](images/docker%20exec%20apache2.png)

Это подтвердило успешную загрузку и распаковку WordPress.

---

### 11. Создание базы данных и пользователя

В контейнере была создана база данных `wordpress` и пользователь `wordpress` с паролем `wordpress`:

```
CREATE DATABASE wordpress;
CREATE USER 'wordpress'@'localhost' IDENTIFIED BY 'wordpress';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

![](images/mysql.png)

![](images/localhost.png)

---

### 12. Тестирование сайта

После пересборки образа и повторного запуска контейнера сайт WordPress был проверен в браузере.

![](images/localhost1.png)

В результате сайт WordPress запускался, а также было подтверждено:

* Apache работает;
* PHP подключён и обрабатывает `.php`-файлы;
* MariaDB запущена;
* WordPress может использовать созданную базу данных.

---

## Ответы на вопросы

### 1. Какие файлы конфигурации были изменены?

Были изменены следующие файлы:

* `files/apache2/000-default.conf`
* `files/apache2/apache2.conf`
* `files/php/php.ini`
* `files/mariadb/50-server.cnf`
* `files/supervisor/supervisord.conf`
* `files/wp-config.php`
* `Dockerfile`

---

### 2. За что отвечает инструкция `DirectoryIndex` в файле конфигурации apache2?

Инструкция `DirectoryIndex` задаёт список файлов, которые Apache будет считать главными файлами каталога и открывать по умолчанию.

Например, строка:

```
DirectoryIndex index.php index.html
```

означает, что при открытии каталога сервер сначала ищет `index.php`, а если его нет - `index.html`.

Для WordPress это важно, потому что основной входной файл сайта - `index.php`.

---

### 3. Зачем нужен файл `wp-config.php`?

Файл `wp-config.php` - это основной конфигурационный файл WordPress.
Он хранит параметры подключения к базе данных: имя базы данных, имя пользователя, пароль, адрес сервера базы данных, префикс таблиц.

Кроме того, в нём могут находиться ключи безопасности и другие параметры WordPress.
Без этого файла WordPress не сможет работать с базой данных и завершить установку.

---

### 4. За что отвечает параметр `post_max_size` в файле конфигурации php?

Параметр `post_max_size` задаёт максимальный размер данных, которые PHP может принять методом `POST`.

Он влияет на отправку форм, загрузку файлов, установку тем и плагинов в WordPress.

Если размер данных превышает это значение, PHP не сможет корректно обработать запрос.

---

### 5. Какие недостатки есть в созданном образе контейнера?

На мой взгляд, у созданного образа есть следующие недостатки:

1. **В одном контейнере находятся сразу Apache, PHP и MariaDB**
   Это неудобно с точки зрения контейнерного подхода. Обычно веб-сервер и база данных запускаются в разных контейнерах.

2. **Нет автоматической инициализации базы данных при старте контейнера**
   После пересоздания контейнера базу и пользователя приходилось создавать вручную.

3. **Используется Supervisor для запуска нескольких процессов в одном контейнере**
   Это работает, но считается менее правильным решением, чем разделение сервисов по отдельным контейнерам.

---

## Выводы

В ходе лабораторной работы был создан Docker-образ для запуска сайта WordPress на базе Apache HTTP Server, PHP и MariaDB. Были извлечены и изменены конфигурационные файлы Apache, PHP и MariaDB, настроен запуск сервисов через Supervisor, а также выполнена установка и настройка WordPress.

В процессе работы были получены практические навыки: создания и настройки `Dockerfile`; работы с конфигурацией Apache, PHP и MariaDB; копирования файлов из контейнера и обратно; настройки WordPress; проверки работы контейнера и веб-приложения.

Итогом работы стал контейнер, в котором запускается сайт WordPress, доступный через браузер.

---

## Библиография

1. Курс Moodle "Контейнеризация и Виртуализация"  
   [https://elearning.usm.md/course/view.php?id=6806](https://elearning.usm.md/course/view.php?id=6806)
2. Редактирование wp-config.php  
   [https://ru.wordpress.org/support/article/editing-wp-config-php/](https://ru.wordpress.org/support/article/editing-wp-config-php/)
3. Мониторинг Supervisord: Упрощение контроля над процессами  
   [https://habr.com/ru/articles/815479/](https://habr.com/ru/articles/815479/)
4. Вопрос по поводу DirectoryIndex в конфигурации  
   [https://ospanel.io/forum/viewtopic.php?t=866](https://ospanel.io/forum/viewtopic.php?t=866)
---
