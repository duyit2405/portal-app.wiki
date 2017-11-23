**Request**

* **Method**: GET
* **URL**: /api/Task/GetCompanyTasks?fromDate={from}toDate={to}
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Task/GetCompanyTasks?fromDate={from}toDate={to}
* **Header:**

    Authorization: Bearer {access token}

* **Description**: Lấy danh sách công việc của công ty để tạo báo cáo tổng hợp công ty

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
    "CompletedRate": 0.0,
    "CreatorDetail": {
      "BusinessEntityID": 583,
      "DisplayName": "Phúc Nguyễn"
    },
    "TaskID": 0,
    "ID": 8,
    "Name": "Công việc",
    "StartDate": "2017-11-14T00:00:00+07:00",
    "Deadline": "2017-12-01T00:00:00+07:00",
    "Description": "Nội dung công việc",
    "Grade": 10,
    "Status": 2,
    "Order": 1,
    "Level": 1
  },
  {
    "MeetingTitle": "",
    "MeetingID": 0,
    "DocumentName": "",
    "DocumentID": 0,
    "OwnerDetail": {
      "BusinessEntityID": 585,
      "DisplayName": "Manager"
    },
    "CollaboratorDetails": [
      {
        "BusinessEntityID": 584,
        "DisplayName": "TEST"
      }
    ],
    "WorkerDetails": [
      {
        "BusinessEntityID": 583,
        "DisplayName": "Phúc Nguyễn"
      }
    ],
    "ViewerDetails": [
      {
        "BusinessEntityID": 584,
        "DisplayName": "TEST"
      }
    ],
    "CompletedRate": 0.0,
    "CreatorDetail": {
      "BusinessEntityID": 585,
      "DisplayName": "Manager"
    },
    "TaskID": 12,
    "ID": 11,
    "Name": "Công việc con",
    "StartDate": "2017-11-21T00:00:00+07:00",
    "Deadline": "2017-11-28T00:00:00+07:00",
    "Description": "ađâsđấấđá",
    "Grade": 0,
    "Status": 1,
    "Order": 1,
    "Level": 1
  },
  {
    "MeetingTitle": "",
    "MeetingID": 0,
    "DocumentName": "",
    "DocumentID": 0,
    "OwnerDetail": {
      "BusinessEntityID": 585,
      "DisplayName": "Manager"
    },
    "CollaboratorDetails": [
      {
        "BusinessEntityID": 584,
        "DisplayName": "TEST"
      }
    ],
    "WorkerDetails": [
      {
        "BusinessEntityID": 583,
        "DisplayName": "Phúc Nguyễn"
      }
    ],
    "ViewerDetails": [
      {
        "BusinessEntityID": 584,
        "DisplayName": "TEST"
      }
    ],
    "CompletedRate": 0.0,
    "CreatorDetail": {
      "BusinessEntityID": 585,
      "DisplayName": "Manager"
    },
    "TaskID": 13,
    "ID": 12,
    "Name": "Công việc con",
    "StartDate": "2017-11-22T00:00:00+07:00",
    "Deadline": "2017-11-22T00:00:00+07:00",
    "Description": "",
    "Grade": 0,
    "Status": 1,
    "Order": 1,
    "Level": 1
  }
]
```