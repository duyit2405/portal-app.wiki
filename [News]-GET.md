**Request**

* **Method**: GET
* **URL**: /api/NewsComment/GetCommentsByNews?newsID={NewsId}&from={from}&count={to}
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/NewsComment/GetCommentsByNews?newsID={NewsId}&from={from}&count={to}
* **Header:**

    Content-Type: application/x-www-form-urlencoded

* **Description**: Lấy danh sách bình luận trong tin tức

* **Note For Response:**

**Parameter URL**: N/A 

* **Response**:

```json
[
  {
    "ID": 4,
    "NewsID": 194,
    "Content": "ABC",
    "CreatedTime": "2017-09-26T08:12:37.927+07:00",
    "LastModified": "2017-09-26T08:12:37.927+07:00",
    "AuthorDisplayName": "Administrator",
    "AuthorID": 21,
    "TotalLike": 0,
    "Avatar": "/Download/avatar/12790/1970/21.jpg?1450319236086",
    "Level": 2,
    "Order": 1,
    "Files": "",
    "Liked": false
  },
  {
    "ID": 5,
    "NewsID": 194,
    "Content": "XYZ",
    "CreatedTime": "2017-09-26T08:12:42.38+07:00",
    "LastModified": "2017-09-26T08:12:42.38+07:00",
    "AuthorDisplayName": "Administrator",
    "AuthorID": 21,
    "TotalLike": 0,
    "Avatar": "/Download/avatar/12790/1970/21.jpg?1450319236086",
    "Level": 2,
    "Order": 2,
    "Files": "",
    "Liked": false
  }
]
```