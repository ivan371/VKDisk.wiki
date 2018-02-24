## Виртуальное окружение
В проекте мы используем python 3.5 с установленной django'й 2.0.2 (см. requirements.txt).
## Настройка БД 
### Для пользователей postgres
После установки postgres, выполняем следующие команды:

`sudo -u postgres psql`

Далее в постгресе выполняем

`CREATE DATABASE vkdisk;`

`CREATE USER vkdisk PASSWORD 'vkdisk';`

`GRANT ALL PRIVILEGES ON DATABASE vkdisk TO vkdisk;`
### Для всех
Далее заполняем django.conf (пример конфига лежит в django.example.conf) в корне проекта. (в качестве ключа SECRET я написал просто lll).

Так же заполняем DB_URL в django.conf. Пример урла лежит в https://github.com/kennethreitz/dj-database-url (для разных БД). Порт для postgres - 5432, для MySQL - 3306. 

Чтобы проверить, что всё работает, выполняем
`./manage.py dbshell`
Если запустился постгресс, то мы успешны.
## Полезные ссылки
1. https://track.mail.ru/blog/topic/view/5699/
2. https://track.mail.ru/blog/view/105/