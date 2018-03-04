## Документы

### Получение списка всех документов
**GET`/api/v1/documents/`**

### Получение списка всех документов в конкретной папке
**GET`/api/v1/documents/?folder=id_folder`**

### Создание документов
**POST`/api/v1/documents/?folder=id_folder&&file=id_file`**

При создании нового документа, мы копируем старый документ в другую папку.

`id_folder` - папка, в которую мы копируем, `id_file` - файл, который мы копируем

_BODY: {title: "title"}_

### Перемещение нескольких документов в папку
**POST`/api/v1/documents/?folder=id_folder&&bulk_update`**

_BODY: {docs: [1, 2, 3]}_

### Копирование нескольких документов в папку
**POST`/api/v1/documents/?folder=id_folder&&bulk_create`**

_BODY: {docs: [1, 2, 3]}_

