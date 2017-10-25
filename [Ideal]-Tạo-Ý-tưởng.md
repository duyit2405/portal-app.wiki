**Request**

* **Method**: POST
* **URL**: /api/Idea/CreateIdea
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Idea/CreateIdea
* **Header:**

  Authorization:Bearer {access_token}

* **Description**: API dùng để tạo ra một ý tưởng mới

* **Tài khoản có thể tích hợp:**    

* **Note For Response:**

- ContentHTML  = ContentText

**Parameter URL**: N/A 

**Data POST**

```json
{
"ContentHtml":"Mô tả chi tiết",
"ContentText":"Mô tả chi tiết",
"Description":"Nội dung tóm tắt",
"Title":"Tiêu đè Ý tưởng"
}
```

* **Response**:

```json
{
  "ID": 3,
  "Title": "Tiêu đè Ý tưởng",
  "Description": "Nội dung tóm tắt",
  "ContentText": "Mô tả chi tiết",
  "ContentHtml": "Mô tả chi tiết",
  "CreatedTime": "2017-10-25T08:54:38.1996531+07:00",
  "LastModified": "2017-10-25T08:54:38.1996531+07:00",
  "Status": 0,
  "AuthorDetail": {
    "BusinessEntityID": 583,
    "DisplayName": "Phúc Nguyễn",
    "Avatar": "/Download/avatar/1037/2116/583.gif?1508656682851"
  },
  "Liked": false,
  "TotalLike": 0,
  "TotalComment": 0,
  "Rating": 0,
  "NumberOfRating": 0
}
```