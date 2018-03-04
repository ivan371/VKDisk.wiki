## Папки

### Получение списка всех папок
**GET`/api/v1/folder/`**

### Получение списка всех папок, лежащих в конкретной папке 
**GET`/api/v1/folder/?folder=id_folder`**

### Получение списка всех чатов
**GET`/api/v1/folder/?chats`**

### Получение списка сортированных и несортированных папок
**GET`/api/v1/folder/?root`**

### Создание новой папки
**POST`/api/v1/folder/?folder=id_folder`**

_BODY: {title: "title"}_

### Перемещение нескольких папок в папку
**POST`/api/v1/folder/?folder=id_folder&&bulk_update`**

_BODY: {folders: [1, 2, 3]}_

### Копирование нескольких папок в папку
**POST`/api/v1/folder/?folder=id_folder&&bulk_create`**

_BODY: {folders: [1, 2, 3]}_


### Изменение названия папки
**PUT`/api/v1/folder/id_folder/`**

_BODY: {title: "title"}_

## Документы

### Получение списка всех документов
**GET`/api/v1/documents/`**

### Получение списка всех документов в конкретной папке
**GET`/api/v1/documents/?folder=id_folder`**

### Перемещение документоа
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

### Изменение названия документа
**PUT`/api/v1/documents/id_docs/`**

_BODY: {title: "title"}_

