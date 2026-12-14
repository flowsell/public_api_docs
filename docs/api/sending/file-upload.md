# SendFileByUpload#

The method is aimed for sending a file that you upload in the request itself, for files that have no public link
(for example an invoice generated on your computer). The request is `multipart/form-data`.

Any file type can be sent: the file extension decides how it is sent. Images, video and audio are sent as media;
any other file (PDF, office documents, archives, ...) is sent as a document with its file name. A caption can be
added to the file.

> The maximum size of an uploaded file is 10 MB. A larger file is rejected with `413`.

## Request

To send a file, you have to execute a request at:

```
POST https://dev.flowsell.me/api/v1/waInstance{{idInstance}}/sendFileByUpload/{{apiTokenInstance}}
```

- `idInstance` - account unique number
- `apiTokenInstance` - account access key

### Request parameters

The parameters are form fields of a `multipart/form-data` body.

| **Parameter** |  **Type**  | **Mandatory** |                                       **Description**                                        |
|:-------------:|:----------:|:-------------:|:--------------------------------------------------------------------------------------------:|
|   `chatId`    | **string** |      Yes      |                              Chat Id, e.g. `77011234567@c.us`                              |
|    `file`     | **binary** |      Yes      |                                       The file to send                                       |
|  `fileName`   | **string** |      No       | File name with extension, e.g. `invoice-123.pdf`. Defaults to the name of the uploaded file |
|   `caption`   | **string** |      No       |                                         File caption                                         |

The file name must have an extension. When the file part has no content type (or `application/octet-stream`),
the type is taken from the extension.

### Request example#

```bash
curl -X POST "https://dev.flowsell.me/api/v1/waInstance{{idInstance}}/sendFileByUpload/{{apiTokenInstance}}" \
  -F chatId=77011234567@c.us \
  -F fileName=invoice-123.pdf \
  -F caption="Invoice #123" \
  -F file=@invoice-123.pdf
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

### Errors#

| **Code** |                                                        **Reason**                                                         |
|:--------:|:-------------------------------------------------------------------------------------------------------------------------:|
|  `400`   | A required field is missing, the file is empty, `fileName` has no extension, the account's provider cannot send uploaded files, or WhatsApp refused the file |
|  `401`   |                                       The account (instance) has no active subscription                                        |
|  `413`   |                                                The file is larger than 10 MB                                                |
|  `500`   |                                                    Unexpected server error                                                     |
|  `504`   |                                              The message id could not be obtained                                              |

Error response body example:

```json
{
    "code": 413,
    "description": "The file exceeds the 10 MB limit."
}
```
