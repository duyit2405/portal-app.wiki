**Request**

* **Method**: GET
* **URL**: /api/Calendar/GetPersonalCalendar?fromDate={from}&toDate={to}

* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Calendar/GetPersonalCalendar?fromDate={from}&toDate={to}
* **Note For URL:**

* **Header:**

  Authorization:Bearer {access_token}

* **Description**: API get lịch cá nhân


* **Note For Response:**


**Parameter URL**: N/A 


* **Response**:

```json
{
  "EventCalendars": [
    {
      "ID": 2207,
      "Title": "sss",
      "Type": "info",
      "ExternalMeetingRoom": "ĐK Lịch",
      "NoticeAt": "2018-01-23T07:00:00+07:00",
      "StartAt": "2018-01-23T08:00:00+07:00",
      "EndAt": "2018-01-23T17:00:00+07:00",
      "LastModified": "2018-01-23T22:31:25.597+07:00",
      "LastEditorDetail": {
        "BusinessEntityID": 583,
        "DisplayName": "Phúc Nguyễn",
        "Avatar": "avatar/1037/2116/P_20171224_215809_vHDR_Auto.jpg"
      },
      "CreateTime": "0001-01-01T00:00:00+07:00",
      "ChairmanDetail": {
        "BusinessEntityID": 584,
        "DisplayName": "TEST",
        "Avatar": "/app/img/default_department_avatar.png",
        "Acronym": "TEST"
      },
      "PreparatorDetails": [
        {
          "BusinessEntityID": 584,
          "DisplayName": "TEST",
          "Avatar": "/app/img/default_department_avatar.png",
          "Acronym": "TEST"
        }
      ],
      "ParticipantDetails": [
        {
          "BusinessEntityID": 584,
          "DisplayName": "TEST",
          "Avatar": "/app/img/default_department_avatar.png",
          "Acronym": "TEST"
        }
      ],
      "GuestDetails": [
        {
          "BusinessEntityID": 584,
          "DisplayName": "TEST",
          "Avatar": "/app/img/default_department_avatar.png",
          "Acronym": "TEST"
        }
      ],
      "ViewerDetails": [],
      "ExternalChairman": "",
      "ExternalPreparators": "",
      "ExternalParticipants": "",
      "ExternalGuests": "",
      "OwnerDetail": {
        "BusinessEntityID": 583,
        "DisplayName": "Phúc Nguyễn",
        "Avatar": "avatar/1037/2116/P_20171224_215809_vHDR_Auto.jpg"
      },
      "OrganizationDetail": {
        "BusinessEntityID": 1,
        "DisplayName": "MobiFone8",
        "Avatar": "/app/img/default_department_avatar.png"
      },
      "CalendarType": 0
    }
  ]
}
```