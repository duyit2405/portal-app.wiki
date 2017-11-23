**Request**

* **Method**: POST
* **URL**: /api/Task/EditTask/

* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Task/EditTask/
* **Note For URL:**

* **Header:**

  Authorization: Bearer {access_token}

* **Description**: API chỉnh sửa công việc


* **Note For Response:**

**Parameter URL**: N/A 
* **Post Data**:
```json
{
  "ID": 12,
  "ParentID": 0,
  "Name": "Công việc con",
  "Description": "",
  "Deadline": "2017-11-22T00:00:00+07:00",
  "StartDate": "2017-11-22T00:00:00+07:00",
  "Status": 1,
  "OwnerID": 585,
  "WorkerIDs": [ 583 ],
  "CollaboratorIDs": [ 584 ],
  "ViewerIDs": [ 584 ],
  "Grade": 0,
  "CompletedRate": 0,
  "Files": ""
}
```

* **Response**: N/A

