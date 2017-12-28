**Request**

* **Method**: GET
* **URL**: /api/Task/GetTaskTreeDetails/{id}?includeAncestors=true
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Task/GetTaskTreeDetails/{id}?includeAncestors=true
* **Header:**

     Authorization:Bearer {access_token}

* **Description**: Lấy cây công việc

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
    "Level": 1,
    "Files": ""
  },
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
        "BusinessEntityID": 584,
        "DisplayName": "TEST"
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
    "ID": 16,
    "Name": "CV1",
    "StartDate": "2017-12-28T00:00:00+07:00",
    "Deadline": "2017-12-28T00:00:00+07:00",
    "Description": "sdádâdâd",
    "Grade": 0,
    "Status": 1,
    "Order": 2,
    "Level": 2,
    "Files": ""
  }
]
```