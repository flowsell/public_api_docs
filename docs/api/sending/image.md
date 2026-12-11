# SendFileByUrl#

The method is aimed for sending a file by a link (URL). Any file type can be sent: the extension in `fileName`
decides how the file is sent. Images, video and audio are sent as media, like in native WhatsApp; any other file
(PDF, office documents, archives, ...) is sent as a document. A caption can be added to the file.

> To send a file that has no public link, use [SendFileByUpload](file-upload.md).

> The minimum interval for sending messages from the queue using the SendFileByUrl method is 5 seconds.

> The maximum size of outgoing files is 100 MB.

## Request

To send a file, you have to execute a request at:

```
POST https://dev.flowsell.me/api/v1/waInstance{{idInstance}}/sendFileByUrl/{{apiTokenInstance}}
```

- `idInstance` - account unique number
- `apiTokenInstance` - account access key

### Request parameters

| **Parameter** |  **Type**  | **Mandatory** |                                  **Description**                                  |
|:-------------:|:----------:|:-------------:|:---------------------------------------------------------------------------------:|
|   `chatId`    | **string** |      Yes      |                                      Chat Id                                      |
|   `urlFile`   | **string** |      Yes      |          Link to outgoing file. The older name `urlImage` is also accepted          |
|  `fileName`   | **string** |      Yes      | File name with extension, e.g. `invoice.pdf`. The extension decides how it is sent |
|   `caption`   | **string** |      No       |                                   File caption                                    |

### Request body example#

Sending a file to a chat:

```json
{
    "chatId": "11001234567@c.us",
    "urlFile": "https://my.site.com/img/horse.png",
    "fileName": "horse.png",
    "caption": "Little horse"
}
```

## Response#

### Response parameters#

| **Parameter** |  **Type**  |   **Description**   |
|:-------------:|:----------:|:-------------------:|
|  `idMessage`  | **string** | Outgoing message Id |

### Response body example#
```json
{
    "idMessage": "3EB0C767D097B7C7C030"
}
```
