**Request**

* **Method**: GET
* **URL**: /api/Calendar/GetCalendarByOrganization?fromDate={from}&toDate={to}
}
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Calendar/GetCalendarByOrganization?fromDate={from}&toDate={to}
* **Note For URL:**
from to có dạng: YYYY/MM/DD hoặc YYYY-MM-DD
* **Header:**

  Authorization:Bearer {access_token}

* **Description**: API dùng để  Lấy danh sách lịch đơn vị


* **Note For Response:**

- ContentHTML  = ContentText

**Parameter URL**: N/A 

**GET**
http://vsn.thenhan.com/api/Calendar/GetCalendarByOrganization?fromDate=2017-10-23&toDate=2017-10-29

* **Response**:

```json
{
  "EventCalendars": [
    {
      "ID": 2122,
      "Title": "Lịch tuần",
      "Type": "info",
      "ExternalMeetingRoom": "Phòng họp ngoài",
      "NoticeAt": "2017-10-26T07:00:00+07:00",
      "StartAt": "2017-10-26T08:00:00+07:00",
      "EndAt": "2017-10-26T17:00:00+07:00",
      "LastModified": "2017-10-29T10:15:19.573+07:00",
      "LastEditorDetail": {
        "BusinessEntityID": 583,
        "DisplayName": "Phúc Nguyễn",
        "Avatar": "/Download/avatar/1037/2116/583.gif?1508656682851"
      },
      "CreateTime": "0001-01-01T00:00:00+07:00",
      "ChairmanDetail": {
        "BusinessEntityID": 21,
        "DisplayName": "Administrator",
        "Avatar": "/Download/avatar/12790/1970/21.jpg?1450319236086"
      },
      "PreparatorDetails": [
        {
          "BusinessEntityID": 21,
          "DisplayName": "Administrator",
          "Avatar": "/Download/avatar/12790/1970/21.jpg?1450319236086"
        }
      ],
      "ParticipantDetails": [
        {
          "BusinessEntityID": 21,
          "DisplayName": "Administrator",
          "Avatar": "/Download/avatar/12790/1970/21.jpg?1450319236086"
        }
      ],
      "GuestDetails": [
        {
          "BusinessEntityID": 21,
          "DisplayName": "Administrator",
          "Avatar": "/Download/avatar/12790/1970/21.jpg?1450319236086"
        }
      ],
      "ViewerDetails": [],
      "ExternalChairman": "",
      "ExternalPreparators": "",
      "ExternalParticipants": "Người tham gia ngoài\\",
      "ExternalGuests": "",
      "OwnerDetail": {
        "BusinessEntityID": 583,
        "DisplayName": "Phúc Nguyễn",
        "Avatar": "/Download/avatar/1037/2116/583.gif?1508656682851"
      },
      "OrganizationDetail": {
        "BusinessEntityID": 584,
        "DisplayName": "TEST",
        "Avatar": "/app/img/default_department_avatar.png",
        "Acronym": "TEST"
      },
      "CalendarType": 1
    }
  ]
}
```