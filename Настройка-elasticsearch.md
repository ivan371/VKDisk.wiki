# Установка сервера elasticsearch
0. **Требование:** JDK >= 8.0 (на всякий случай пропишите `export $JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/:$JAVA_HOME`)
1. Скачайте [elasticsearch](https://www.elastic.co/downloads/past-releases/elasticsearch-6-1-0)
2. Распакуйте и запустите скрипт `bin/elasticsearch` (**не как root**) в распаке.
3. Дайте эластике раскрыть свой потенциал, затем проверьте, что потенциал действительно раскрыт при помощи `curl http://localhost:9200/`

# Работа rest-framework-elasticsearch
1. В `document/search_indexes.py` лежит модель для индексации. Так же есть закомментированный код, который нужно раскомментировать перед стартом сервера, а затем закомментировать обратно (мы создаём таблицу индексов в эластике)
2. В `core/parser.py` лежит парсер доков. Функция `GetText()` вызывается в `document/handlers.py`. Если всё ок, то возвращает часть текста (эластика может индексировать только по 2кб на 1 поле), если нет, то возвращает пустой текст.
3. В `document/signals.py` сигналы для индексации при добавлении/удалении документа.
4. В `document/views.py` есть вьюха для поиска документов, которая отображается по урлу `api/v1/list` (`api/v1/documents` у нас никуда не делся. Он остался. Просто теперь при переходе на `api/v1/` мы увидим, что документы у нас лежат в list, а не в documents, что не является правдой. list - результат поиска, documents - список ВСЕХ документов) (см. `application/urls.py`)
5. В `document/serializers.py` лежит `DocumentDataSerializer` который и выдаёт нам результат поиска в виде JSON'ов.

# Как работает поиск
## Фильтр по названию
`^api/v1/list?title=<Текст заголовка>`
## Фильтр по содержимому (вряд ли пригодится)
`^api/v1/list?text=<Текст содержимого>`
## Фильтр по id папки
`^api/v1/list?folder_id=<id папки>`
## Фильтр по типу папки
`^api/v1/list?folder_type=<type папки>`
## Поиск и по названию, и по содержимому
`^api/v1/list?search=<Текст поиска>`
## Сортировка по дате создания (ascending)
`^api/v1/list?ordering=<Поле сортировки (доступны только created, title, id (это id документа))>`
## Сортировка по дате создания (descending)
`^api/v1/list?ordering=-<Поле сортировки (доступны только created, title, id (это id документа))>`
## Пример поиска в папке с сортировкой дате создания
`^api/v1/list?folder_id=3432&ordering=created>`

# Работа с сервером elasticsearch
## Проверка наличия индексов
`curl 'http://localhost:9200/document/'`
## Удаление индексов
`curl -XDELETE 'http://localhost:9200/document/'`