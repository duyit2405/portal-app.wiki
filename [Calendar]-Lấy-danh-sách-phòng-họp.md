**Request**

* **Method**: GET
* **URL**: /api/MeetingRoom/GetMeetingRooms

* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/MeetingRoom/GetMeetingRooms
* **Note For URL:**

* **Header:**

  Authorization:Bearer {access_token}

* **Description**: API dùng để lấy danh sách phòng họp


* **Note For Response:**


**Parameter URL**: N/A 

* **Response**:

```json
[
  {
    "ID": 5,
    "Room": "Phòng họp lầu 2",
    "Address": "",
    "LastModified": "2016-07-01T18:41:29.997+07:00"
  },
  {
    "ID": 6,
    "Room": "Phòng họp lầu 1",
    "Address": "",
    "LastModified": "2016-07-01T18:41:04.297+07:00"
  },
  {
    "ID": 7,
    "Room": "Phòng họp lầu 3",
    "Address": "",
    "LastModified": "2016-07-01T18:41:13.303+07:00"
  },
  {
    "ID": 8,
    "Room": "Phòng họp lầu 4",
    "Address": "",
    "LastModified": "2016-07-01T18:41:17.357+07:00"
  }
]
```