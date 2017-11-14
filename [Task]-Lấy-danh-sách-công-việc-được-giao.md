**Request**

* **Method**: GET
* **URL**: /api/Task/GetAssignedTasks/
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Task/GetAssignedTasks/
* **Header:**

     Authorization:Bearer {access_token}

* **Description**: Lấy danh sách công việc được giao

* **Note For Response:**

**Parameter URL**: N/A 


* **Response**:

```json
[
  {
    "MeetingTitle": "",
    "MeetingID": 0,
    "DocumentName": "",
    "DocumentID": 0,
    "OwnerDetail": {
      "BusinessEntityID": 583,
      "DisplayName": "Phúc Nguyễn"
    },
    "CollaboratorDetails": [
      {
        "BusinessEntityID": 584,
        "DisplayName": "TEST"
      }
    ],
    "WorkerDetails": [
      {
        "BusinessEntityID": 585,
        "DisplayName": "Manager"
      }
    ],
    "ViewerDetails": [
      {
        "BusinessEntityID": 584,
        "DisplayName": "TEST"
      }
    ],
    "RequestEndingTaskAuthors": [],
    "CompletedRate": 0.0,
    "CreatorDetail": {
      "BusinessEntityID": 583,
      "DisplayName": "Phúc Nguyễn"
    },
    "ID": 8,
    "Name": "Công việc",
    "StartDate": "2017-11-14T00:00:00+07:00",
    "Deadline": "2017-12-01T00:00:00+07:00",
    "Description": "Nội dung công việc",
    "Grade": 0,
    "Status": 1,
    "Files": "226. Tam ly hoc su pham dai hoc.chm:/2016/201711141459438759.chm"
  }
]

```