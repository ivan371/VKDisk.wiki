## Folders

_List of folders_

**GET`/api/v1/folder/`**

_List of folders in particular folder_ 

**GET`/api/v1/folder/?folder=id_folder`**

_List of chats_

**GET`/api/v1/folder/?type=chat`**

_List of source documents_

**GET`/api/v1/folder/?type=root`**

_Create new folder_

**POST`/api/v1/folder/?folder=id_folder`**

_BODY: {title: "title"}_

_Replace folders to folder_

**POST`/api/v1/folder/?folder=id_folder&&bulk_update`**

_BODY: {folders: [1, 2, 3]}_

_Copy folders to folder_

**POST`/api/v1/folder/?folder=id_folder&&bulk_create`**

_BODY: {folders: [1, 2, 3]}_


_Change folder name_

**PUT`/api/v1/folder/id_folder/`**

_BODY: {title: "title"}_

## Documents

_List of all documents_

**GET`/api/v1/documents/`**

_List of all documents in particular folder_

**GET`/api/v1/documents/?folder=id_folder`**

_Replace one document_

**POST`/api/v1/documents/?root`**

We copy the document to new folder

_BODY: {folder: "folder"}_

_Replace some documents to the folder_

**POST`/api/v1/documents/?folder=id_folder&&bulk_update`**

_BODY: {docs: [1, 2, 3]}_

_Copy some documents to the folder_

**POST`/api/v1/documents/?folder=id_folder&&bulk_create`**

_BODY: {docs: [1, 2, 3]}_

_Change document name_

**PUT`/api/v1/documents/id_docs/`**

_BODY: {title: "title"}_

## Paggination

For paggination you need to get the particular page. For example

**GET`/api/v1/folder/?type=root&&page=2`**
