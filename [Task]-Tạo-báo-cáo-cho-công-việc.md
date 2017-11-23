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

```