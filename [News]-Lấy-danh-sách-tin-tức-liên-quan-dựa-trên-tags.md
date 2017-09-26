> **Request**

* **Method**: GET
* **URL**: /api/News/GetRelatedNewsByNewsTags/{NewsId}?from={from}&count={count}&status=1
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/News/GetRelatedNewsByNewsTags/{NewsId}?from={from}&count={count}&status=1
* **Header:**
    Authorization: Bearer {access token}

* **Description**: Lấy danh sách tin tức liên quan dựa trên tags
* **Note For Response:**

**Parameter URL**: N/A 

{NewsId}: của tin tức nào thì lấy theo id của tin tức đó    
{from}: Vừa vào thì default = 1   
{count}: = 10   

* **Response**:

```json
[
  {
    "ID": 22,
    "Title": "Lễ công bố Quyết định bổ nhiệm Lãnh đạo các đơn vị trực thuộc Công ty Dịch vụ MobiFone Khu vực 8",
    "Description": "Sau 02 đợt bổ nhiệm các vị trí Lãnh đạo chủ chốt của Công ty Dịch vụ Khu vực 8, ngày 10/04/2015, Lễ công bố Quyết định bổ nhiệm 28 Lãnh đạo các đơn vị trực thuộc đã diễn ra",
    "Status": 1,
    "CoverUrl": "http://portal.mobifone8.com.vn/Temp/201512110822027925.jpg",
    "CreatedTime": "2015-12-10T18:21:04.727+07:00",
    "LastModified": "2015-12-11T08:22:41.67+07:00",
    "PublishedDate": "2015-04-10T17:58:00+07:00",
    "TotalRead": 3,
    "TotalLike": 0,
    "Liked": false,
    "AuthorDetail": {
      "BusinessEntityID": 21,
      "DisplayName": "Administrator"
    },
    "TopicDetail": {
      "ID": 2,
      "Name": "Tin nội bộ",
      "OrganizationID": 1,
      "LastModified": "0001-01-01T00:00:00+07:00",
      "AuthorID": 21,
      "Order": 2,
      "Status": 0
    }
  }
]
```