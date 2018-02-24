## Виртуальное окружение
В папке env у нас лежит python 3.5 с установленной django'й 2.0.2 (см. requirements.txt).
## Настройка БД
После установки postgres, выполняем следующие команды:

`sudo -u postgres psql`

Далее в постгресе выполняем

`CREATE DATABASE vkdisk;`

`CREATE USER vkdisk PASSWORD 'vkdisk';`

`GRANT ALL PRIVILEGES ON DATABASE vkdisk TO vkdisk;`

Далее заполняем django.conf в корне проекта. (в качестве ключа SECRET я написал просто lll).

Чтобы проверить, что всё работает, выполняем
`./manage.py dbshell`
Если запустился постгресс, то мы успешны.
## Полезные ссылки
1. https://track.mail.ru/blog/topic/view/5699/
2. https://track.mail.ru/blog/view/105/