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
  "Title": "Cuộc họp CN",
  "Type": "success",
  "MeetingRoomID": 6,
  "ExternalMeetingRoom": "",
  "NoticeAt": "2017-10-29T07:00:00+07:00",
  "Description": null,
  "Content": null,
  "StartAt": "2017-10-29T08:00:00+07:00",
  "EndAt": "2017-10-29T17:00:00+07:00",
  "ChairmanID": null,
  "ExternalChairman": "Người khác",
  "PreparatorIDs": [ 21 ],
  "ExternalPreparators": "",
  "ParticipantIDs": [ 21 ],
  "ExternalParticipants": "",
  "GuestIDs": [ 21 ],
  "ExternalGuests": "",
  "Status": "1",
  "draggable": false,
  "resizable": false,
  "CalendarType": 0,
  "isAdding": true,
  "externalGuests": "Người ngoài",
  "externalParticipants": "Người khác",
  "externalPreparators": "Người ngoài"
}
```json

* **Response**:

```json
{
  "ID": 2124,
  "Title": "Cuộc họp CN",
  "Type": "success",
  "ExternalMeetingRoom": "",
  "NoticeAt": "2017-10-29T07:00:00+07:00",
  "StartAt": "2017-10-29T08:00:00+07:00",
  "EndAt": "2017-10-29T17:00:00+07:00",
  "LastModified": "2017-10-29T09:45:25.5223612+07:00",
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
  "ExternalChairman": "Người khác",
  "ExternalPreparators": "Người ngoài",
  "ExternalParticipants": "Người khác",
  "ExternalGuests": "Người ngoài",
  "CalendarType": 0
}
```