## Folders

### List of all folders

**GET** `/api/v1/folders/`

### List of folders without chat folders

**GET** `/api/v1/folders/?root`

### List of recursive route to folder

**GET** `/api/v1/folders/folderId/?recursive`

### List of folders in particular folder

**GET**`/api/v1/folders/?folder=id_folder`

### List of chats

**GET**`/api/v1/folders/?type=chat`

### Create new folder

**POST**`/api/v1/folder/?folder=id_folder`

_BODY: {title: "title"}_

### Replace folders to folder

**POST**`/api/v1/folder/?folder=id_folder&&bulk_update`

_BODY: {folders: [1, 2, 3]}_

### Copy folders to folder

**POST**`/api/v1/folder/?folder=id_folder&&bulk_create`

_BODY: {folders: [1, 2, 3]}_


### Change folder name_

**PUT**`/api/v1/folder/id_folder/`

_BODY: {title: "title"}_

## Documents

### List of source documents

**GET**`/api/v1/folder/?type=root`

### Large list of source documents(by 1000 files)

**GET**`/api/v1/folder/?type=large`

### List of all documents

**GET**`/api/v1/documents/`

### List of all documents in particular folder
**GET**`/api/v1/documents/?folder=id_folder`

### Replace one document
**POST**`/api/v1/documents/?root`

We copy the document to new folder

_BODY: {folder: "folder"}_

### Replace some documents to the folder
**POST**`/api/v1/documents/?folder=id_folder&&bulk_update`

_BODY: {docs: [1, 2, 3]}_

### Copy some documents to the folder
**POST**`/api/v1/documents/?folder=id_folder&&bulk_create`

_BODY: {docs: [1, 2, 3]}_

### Change document name
**PUT**`/api/v1/documents/id_docs/`

_BODY: {title: "title"}_

## Paggination

For paggination you need to get the particular page. For example

**GET**`/api/v1/folder/?type=root&&page=2`
