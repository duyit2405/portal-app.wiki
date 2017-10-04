**Request**

* **Method**: GET
* **URL**: /api/IdeaComment/GetCommentsByIdea/{IdealId}?from={from}&count={count}

* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/IdeaComment/GetCommentsByIdea/{IdealId}?from={from}&count={count}
* **Header:**
    Authorization: Bearer {access token}

* **Description**: LLấy danh sách bình luận ý tưởng

* **Note For Response:**

**Parameter URL**: N/A 


* **Response**:

```json
[
  {
    "ID": 3,
    "IdeaID": 2,
    "Content": "<p>abc</p>",
    "CreatedTime": "2017-10-04T21:56:06.007+07:00",
    "LastModified": "2017-10-04T21:56:06.007+07:00",
    "TotalLike": 0,
    "Level": 1,
    "Order": 1,
    "Liked": false,
    "AuthorDetail": {
      "BusinessEntityID": 583,
      "DisplayName": "Nguyễn Phúc",
      "Avatar": "/app/img/default_avatar.jpeg"
    }
  },
  {
    "ID": 4,
    "IdeaID": 2,
    "Content": "<p>xyz</p>",
    "CreatedTime": "2017-10-04T21:56:15.043+07:00",
    "LastModified": "2017-10-04T21:56:34.787+07:00",
    "TotalLike": 0,
    "Level": 2,
    "Order": 2,
    "Liked": false,
    "AuthorDetail": {
      "BusinessEntityID": 583,
      "DisplayName": "Nguyễn Phúc",
      "Avatar": "/app/img/default_avatar.jpeg"
    }
  },
  {
    "ID": 5,
    "IdeaID": 2,
    "Content": "<p>Bình luận 2</p>",
    "CreatedTime": "2017-10-04T21:57:16.76+07:00",
    "LastModified": "2017-10-04T21:57:16.76+07:00",
    "TotalLike": 0,
    "Level": 1,
    "Order": 3,
    "Liked": false,
    "AuthorDetail": {
      "BusinessEntityID": 583,
      "DisplayName": "Nguyễn Phúc",
      "Avatar": "/app/img/default_avatar.jpeg"
    }
  }
]

```