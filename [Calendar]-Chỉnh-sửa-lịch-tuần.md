**Request**

* **Method**: POST
* **URL**: /api/Calendar/EditCompanyEvent

* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Calendar/EditCompanyEvent
* **Note For URL:**

* **Header:**

  Authorization:Bearer {access_token}

* **Description**: API chỉnh sửa lịch công ty


* **Note For Response:**


**Parameter URL**: N/A 
* **Post Data**:
```json

  {
  "ID": 2121,
  "Title": "Lịch 2",
  "Type": "info",
  "MeetingRoomDetail": {
    "ID": 5
  },
  "ExternalMeetingRoom": "Phòng ngoài",
  "ChairmanDetail": {
    "BusinessEntityID": 21
  },
  "PreparatorDetails": [
    {
      "BusinessEntityID": 331
    },
    {
      "BusinessEntityID": 333
    }
  ],
  "ParticipantDetails": [
    {
      "BusinessEntityID": 451
    },
    {
      "BusinessEntityID": 462
    }
  ],
  "GuestDetails": [
    {
      "BusinessEntityID": 408
    },
    {
      "BusinessEntityID": 422
    }
  ],
  "ViewerDetails": [],
  "ExternalChairman": "",
  "ExternalPreparators": "",
  "ExternalParticipants": "",
  "ExternalGuests": "",
  "CalendarType": 1,
  "isEditing": true,
  "isAdding": false,
  "ParticipantIDs": [ 21 ],
  "ChairmanID": 21,
  "PreparatorIDs": [ 21 ],
  "GuestIDs": [ 21 ],
  "externalGuests": "",
  "externalParticipants": "",
  "externalPreparators": "",
  "MeetingRoomID": null
}

```

* **Response**: N/A

```json

```