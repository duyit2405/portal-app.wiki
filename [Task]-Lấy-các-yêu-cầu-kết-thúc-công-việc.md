**Request**

* **Method**: GET
* **URL**: //api/Task/GetEndingTasks/
* **FULL URL WITH SERVER**: http://vsn.thenhan.com//api/Task/GetEndingTasks/
* **Header:**

     Authorization:Bearer {access_token}

* **Description**: Lấy các yêu cầu kết thúc công việc

* **Note For Response:**

**Parameter URL**: N/A 

**Data POST** N/A

```json

```

* **Response**:
```json
[
  {
    "Task": {
      "ID": 41,
      "TaskID": 0,
      "TaskRootID": 41,
      "Name": "CV",
      "Description": "CC",
      "LastModified": "2018-01-03T19:50:38.843+07:00",
      "Deadline": "2018-01-31T00:00:00+07:00",
      "StartDate": "2018-01-03T00:00:00+07:00",
      "OwnerDetail": {
        "BusinessEntityID": 585,
        "DisplayName": "Manager",
        "Avatar": "/Download/avatar/2420/1618/585.jpg?1514128068804"
      },
      "CreatorDetail": {
        "BusinessEntityID": 583,
        "DisplayName": "Phúc Nguyễn",
        "Avatar": "http://vsn.thenhan.com/download/\"avatar/1037/2116/536927706.218913.jpg\""
      },
      "WorkerDetails": [
        {
          "BusinessEntityID": 583,
          "DisplayName": "Phúc Nguyễn",
          "Avatar": "http://vsn.thenhan.com/download/\"avatar/1037/2116/536927706.218913.jpg\""
        }
      ],
      "CollaboratorDetails": [],
      "RequestEndingTaskAuthors": [
        {
          "BusinessEntityID": 583,
          "DisplayName": "Phúc Nguyễn",
          "Avatar": "http://vsn.thenhan.com/download/\"avatar/1037/2116/536927706.218913.jpg\""
        }
      ],
      "MeetingID": 0,
      "MeetingTitle": "",
      "DocumentID": 0,
      "DocumentName": "",
      "Level": 1,
      "Order": 1,
      "CompletedRate": 0.0,
      "Grade": 0,
      "Files": "",
      "Status": 1
    },
    "RequestAuthor": [
      {
        "BusinessEntityID": 583,
        "DisplayName": "Phúc Nguyễn",
        "Avatar": "http://vsn.thenhan.com/download/\"avatar/1037/2116/536927706.218913.jpg\""
      }
    ]
  },
  {
    "Task": {
      "ID": 49,
      "TaskID": 0,
      "TaskRootID": 49,
      "Name": "cv 16",
      "Description": "",
      "LastModified": "2018-01-16T09:58:15.11+07:00",
      "Deadline": "2018-01-27T09:57:43+07:00",
      "StartDate": "2018-01-16T09:57:40+07:00",
      "OwnerDetail": {
        "BusinessEntityID": 585,
        "DisplayName": "Manager",
        "Avatar": "/Download/avatar/2420/1618/585.jpg?1514128068804"
      },
      "CreatorDetail": {
        "BusinessEntityID": 585,
        "DisplayName": "Manager",
        "Avatar": "/Download/avatar/2420/1618/585.jpg?1514128068804"
      },
      "WorkerDetails": [
        {
          "BusinessEntityID": 583,
          "DisplayName": "Phúc Nguyễn",
          "Avatar": "http://vsn.thenhan.com/download/\"avatar/1037/2116/536927706.218913.jpg\""
        }
      ],
      "CollaboratorDetails": [],
      "RequestEndingTaskAuthors": [
        {
          "BusinessEntityID": 583,
          "DisplayName": "Phúc Nguyễn",
          "Avatar": "http://vsn.thenhan.com/download/\"avatar/1037/2116/536927706.218913.jpg\""
        }
      ],
      "MeetingID": 0,
      "MeetingTitle": "",
      "DocumentID": 0,
      "DocumentName": "",
      "Level": 1,
      "Order": 1,
      "CompletedRate": 39.0,
      "Grade": 0,
      "Files": "",
      "Status": 1
    },
    "RequestAuthor": [
      {
        "BusinessEntityID": 583,
        "DisplayName": "Phúc Nguyễn",
        "Avatar": "http://vsn.thenhan.com/download/\"avatar/1037/2116/536927706.218913.jpg\""
      }
    ]
  }
]
```