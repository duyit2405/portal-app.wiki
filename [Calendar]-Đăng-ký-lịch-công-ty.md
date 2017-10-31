**Request**

* **Method**: POST
* **URL**: /api/Calendar/RegisterCompanyEvent

* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Calendar/RegisterCompanyEvent
* **Note For URL:**

* **Header:**

  Authorization:Bearer {access_token}

* **Description**: API Đăng ký lịch công ty


* **Note For Response:**


**Parameter URL**: N/A 
* **Post Data**:
```json
{
    
"chairmanID": null,
"externalChairman":"Người ngoài",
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

* **Response**:

```json
{
  "ID": 2134,
  "Title": "Cuộc hop",
  "Type": "success",
  "ExternalMeetingRoom": "Phòng họp ngoài",
  "NoticeAt": "2017-11-01T08:00:00+07:00",
  "StartAt": "2017-11-01T08:00:00+07:00",
  "EndAt": "2017-11-01T12:00:00+07:00",
  "LastModified": "2017-10-31T22:51:32.9363182+07:00",
  "CreateTime": "0001-01-01T00:00:00+07:00",
  "PreparatorDetails": [],
  "ParticipantDetails": [],
  "GuestDetails": [],
  "ViewerDetails": [],
  "ExternalChairman": "Người ngoài",
  "ExternalPreparators": "người 1, người 2",
  "ExternalParticipants": "người 1, người 2",
  "Description": "Mô tả cuộc họp",
  "ExternalGuests": "người 1, người 2",
  "Content": "Nội dung họp",
  "CalendarType": 1
}
```