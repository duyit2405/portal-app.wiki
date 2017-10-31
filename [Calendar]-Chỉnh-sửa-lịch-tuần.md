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

 "ID": 2134,  
"chairmanID": null,
"externalChairman":"Người ngoà assss",
"preparatorIDs": null,
"externalPreparators":"người 1, người 2",
"participantIDs": null,
"externalParticipants":"người 1, người 2",
"guestIDs": [],
"externalGuests":"người 1, người 2",
"status": 1,
"calendarType":1,
"title":"Cuộc hop",
"meetingRoomID":null,
"externalMeetingRoom": "Phòng họp ngoài",
"type": "success",
"noticeAt":"2017-11-01T08:00:00+07:00",
"description": "Mô tả cuộc họp",
"content": "Nội dung họp",
"startAt":"2017-11-01T08:00:00+07:00",
"endAt": "2017-11-01T12:00:00+07:00"
}

```

* **Response**: N/A

```json

```