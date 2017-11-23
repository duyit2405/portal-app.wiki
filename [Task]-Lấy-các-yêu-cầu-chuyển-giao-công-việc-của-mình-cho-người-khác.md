**Request**

* **Method**: GET
* **URL**: /api/Task/GetSentTransferRequests/
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Task/GetSentTransferRequests/
* **Header:**

     Authorization:Bearer {access_token}

* **Description**: Lấy các yêu cầu chuyển giao công việc của mình cho người khác

* **Note For Response:**

**Parameter URL**: N/A 

**Data POST** N/A

```json

```

* **Response**: N/A

```json
[
  {
    "ID": 0,
    "Time": "2017-11-23T10:21:59.143+07:00",
    "Sender": {
      "BusinessEntityID": 583,
      "DisplayName": "Phúc Nguyễn",
      "Avatar": "avatar/1037/2116/hinh-anh-dep-ve-cho-boo-cute-1.jpg"
    },
    "Receiver": {
      "BusinessEntityID": 584,
      "DisplayName": "TEST",
      "Avatar": "/app/img/default_department_avatar.png",
      "Acronym": "TEST"
    },
    "Task": {
      "ID": 12,
      "TaskID": 13,
      "TaskRootID": 12,
      "Name": "Công việc con",
      "Description": "",
      "LastModified": "2017-11-22T12:27:51.26+07:00",
      "Deadline": "2017-11-22T00:00:00+07:00",
      "StartDate": "2017-11-22T00:00:00+07:00",
      "OwnerDetail": {
        "BusinessEntityID": 585,
        "DisplayName": "Manager"
      },
      "CreatorDetail": {
        "BusinessEntityID": 585,
        "DisplayName": "Manager"
      },
      "WorkerDetails": [
        {
          "BusinessEntityID": 583,
          "DisplayName": "Phúc Nguyễn"
        }
      ],
      "CollaboratorDetails": [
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
    "OwnerStatus": 0,
    "ReceiverStatus": 0
  }
]
```