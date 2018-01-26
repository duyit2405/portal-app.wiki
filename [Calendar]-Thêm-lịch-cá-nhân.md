**Request**

* **Method**: POST
* **URL**: /api/Calendar/CreatePersonalEvent

* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Calendar/CreatePersonalEvent
* **Note For URL:**

* **Header:**

  Authorization:Bearer {access_token}

* **Description**: API Thêm lịch cá nhân


* **Note For Response:**


**Parameter URL**: N/A 
* **Post Data**:
```json
{
"SharedViewerIDs":[585],
"title":"Cuộc hop",
"meetingRoomID":null,
"externalMeetingRoom": "Phòng họp ngoài",
"type": "success",
"noticeAt":"2018-11-05T08:00:00+07:00",
"content": "Nội dung họp",
"startAt":"2018-01-25T08:00:00+07:00",
"endAt": "2018-01-25T12:00:00+07:00"
}
```

* **Response**:

```json

```