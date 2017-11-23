**Request**

* **Method**: POST
* **URL**: /api/Task/SendReport/

* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Task/SendReport/
* **Note For URL:**

* **Header:**

  Authorization:Bearer {access_token}

* **Description**: API Tạo báo cáo công việc


* **Note For Response:**


**Parameter URL**: N/A 
* **Post Data**:
SendEmail và SendSMS: vui lòng chọn false khi test
```json
{
  "ID": 0,
  "TaskID": 13,
  "TaskGroupID": 12,
  "Title": "",
  "Content": "ABC",
  "SuggestEndTask": false,
  "Files": ".gitattributes:/2016/201711231015423907.gitattributes|.gitignore:/2016/201711231015426094.gitignore",
  "SendEmail": false,
  "SendSMS": false
}
```

* **Response**:

```json
{
  "ID": 6,
  "TaskGroupID": 12,
  "Title": "",
  "Content": "ABC",
  "CreateTime": "2017-11-23T10:15:53.5747704+07:00",
  "AuthorDetail": {
    "BusinessEntityID": 583,
    "DisplayName": "Phúc Nguyễn",
    "Avatar": "avatar/1037/2116/hinh-anh-dep-ve-cho-boo-cute-1.jpg"
  },
  "SuggestEndTask": false,
  "Files": ".gitattributes:/2016/201711231015423907.gitattributes|.gitignore:/2016/201711231015426094.gitignore"
}
```