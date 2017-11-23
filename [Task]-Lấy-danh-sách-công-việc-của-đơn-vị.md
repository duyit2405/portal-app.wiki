**Request**

* **Method**: GET
* **URL**: /api/Task/GetInternalTasks?FromDate={from}toDate={to}
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Task/GetInternalTasks?FromDate={from}toDate={to}
* **Header:**

    Authorization: Bearer {access token}

* **Description**: Lấy danh sách công việc của đơn vị để tạo báo cáo tổng hợp đơn vị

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