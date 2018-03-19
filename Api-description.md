## Folders

_ List of folders_
**GET`/api/v1/folder/`**

_ List of folders in particular folder 
**GET`/api/v1/folder/?folder=id_folder`**

_ List of chats
**GET`/api/v1/folder/?type=chat`**

### List of source documents
**GET`/api/v1/folder/?type=root`**

### Create new folder
**POST`/api/v1/folder/?folder=id_folder`**

_BODY: {title: "title"}_

### Replace folders to folder
**POST`/api/v1/folder/?folder=id_folder&&bulk_update`**

_BODY: {folders: [1, 2, 3]}_

### Copy folders to folder
**POST`/api/v1/folder/?folder=id_folder&&bulk_create`**

_BODY: {folders: [1, 2, 3]}_


### Change folder name
**PUT`/api/v1/folder/id_folder/`**

_BODY: {title: "title"}_

## Documents

_ List of all documents
**GET`/api/v1/documents/`**

_ List of all documents in particular folder
**GET`/api/v1/documents/?folder=id_folder`**

_ Replace one document
**POST`/api/v1/documents/?root`**

We copy the document to new folder

_BODY: {folder: "folder"}_

_ Replace some documents to the folder
**POST`/api/v1/documents/?folder=id_folder&&bulk_update`**

_BODY: {docs: [1, 2, 3]}_

_ Copy some documents to the folder
**POST`/api/v1/documents/?folder=id_folder&&bulk_create`**

_BODY: {docs: [1, 2, 3]}_

_ Change document name
**PUT`/api/v1/documents/id_docs/`**

_BODY: {title: "title"}_

## Paggination

For paggination you need to get the particular page. For example

**GET`/api/v1/folder/?type=root&&page=2`**
