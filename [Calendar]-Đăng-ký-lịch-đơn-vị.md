**Request**

* **Method**: POST
* **URL**: /api/Calendar/RegisterOrganizationEvent

* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Calendar/RegisterOrganizationEvent
* **Note For URL:**

* **Header:**

  Authorization:Bearer {access_token}

* **Description**: API Đăng ký lịch công ty


* **Note For Response:**


**Parameter URL**: N/A 
* **Post Data**:
```json
{
 "chairmanID": 583,
"externalChairman":"người 1, người 2",
"preparatorIDs": [583],
"externalPreparators":"người 1, người 2",
"participantIDs": [583],
"externalParticipants":"người 1, người 2",
"guestIDs": [583],
"externalGuests":"người 1, người 2",
"status": 1,
"title":"Cuộc hop",
"meetingRoomID":null,
"externalMeetingRoom": "Phòng họp ngoài",
"type": "success",
"noticeAt":"2017-11-05T08:00:00+07:00",
"description": "Mô tả cuộc họp",
"content": "Nội dung họp",
"startAt":"2017-11-05T08:00:00+07:00",
"endAt": "2017-11-05T12:00:00+07:00"
}
```

* **Response**:

```json
{
  "ID": 2140,
  "Title": "Cuộc hop",
  "Type": "success",
  "ExternalMeetingRoom": "Phòng họp ngoài",
  "NoticeAt": "2017-11-05T08:00:00+07:00",
  "StartAt": "2017-11-05T08:00:00+07:00",
  "EndAt": "2017-11-05T12:00:00+07:00",
  "LastModified": "2017-11-07T08:36:20.5981952+07:00",
  "CreateTime": "0001-01-01T00:00:00+07:00",
  "PreparatorDetails": [
    {
      "BusinessEntityID": 0
    }
  ],
  "ParticipantDetails": [
    {
      "BusinessEntityID": 0
    }
  ],
  "GuestDetails": [
    {
      "BusinessEntityID": 0
    }
  ],
  "ViewerDetails": [],
  "ExternalChairman": "người 1, người 2",
  "ExternalPreparators": "người 1, người 2",
  "ExternalParticipants": "người 1, người 2",
  "Description": "Mô tả cuộc họp",
  "ExternalGuests": "người 1, người 2",
  "Content": "Nội dung họp",
  "CalendarType": 0
}
```