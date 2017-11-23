**Request**

* **Method**: GET
* **URL**: /api/Task/GetTaskReports/{TaskId}

* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Task/GetTaskReports/{TaskId}
* **Note For URL:**

* **Header:**

  Authorization:Bearer {access_token}

* **Description**: API lấy báo cáo công việc


* **Note For Response:**


**Parameter URL**: N/A 
* **Post Data**:


* **Response**:

```json
[
  {
    "ID": 6,
    "TaskGroupID": 12,
    "Title": "",
    "Content": "ABC",
    "CreateTime": "2017-11-23T10:15:53.577+07:00",
    "AuthorDetail": {
      "BusinessEntityID": 583,
      "DisplayName": "Phúc Nguyễn"
    },
    "SuggestEndTask": false,
    "Files": ".gitattributes:/2016/201711231015423907.gitattributes|.gitignore:/2016/201711231015426094.gitignore"
  },
  {
    "ID": 5,
    "TaskGroupID": 12,
    "Title": "",
    "Content": "Báo cáo 2",
    "CreateTime": "2017-11-23T09:01:56.897+07:00",
    "AuthorDetail": {
      "BusinessEntityID": 583,
      "DisplayName": "Phúc Nguyễn"
    },
    "SuggestEndTask": false,
    "Files": "patents.txt:/2016/201711230901461758.txt|trademarks.txt:/2016/201711230901461758.txt"
  },
  {
    "ID": 4,
    "TaskGroupID": 12,
    "Title": "",
    "Content": "Báo cáo công việc",
    "CreateTime": "2017-11-23T09:00:40.21+07:00",
    "AuthorDetail": {
      "BusinessEntityID": 583,
      "DisplayName": "Phúc Nguyễn"
    },
    "SuggestEndTask": false,
    "Files": "snapshot_blob.bin:/2016/201711230900316453.bin"
  }
]
```