**Request**

* **Method**: POST
* **URL**: /api/Task/ConfirmTransferRequest/
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Task/ConfirmTransferRequest/
* **Header:**

     Authorization:Bearer {access_token}

* **Description**: Xác nhận chuyển giao

* **Note For Response:**

**Parameter URL**: N/A 

**Data POST** Status: 2 - Đồng ý, 1 - Từ chối, ID: TaskID

```json
{
  "ID": 13,
  "Status": 2
}
```

* **Response**: N/A

```json
```