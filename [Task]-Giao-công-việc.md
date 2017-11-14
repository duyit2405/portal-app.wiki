**Request**

* **Method**: POST
* **URL**: /api/Task/CreateTask/
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Task/CreateTask/
* **Header:**
     Authorization:Bearer {access_token}

* **Description**: Giao công việc

**Parameter URL**: N/A 

**Data POST**

```json
{
  "ID": 0,
  "ParentID": 0,
  "Name": "Công việc giao",
  "Description": "<p>Nội dung công việc</p><p><br></p>",
  "Deadline": "2017-11-25T00:00:00+07:00",
  "StartDate": "2017-11-14T00:00:00+07:00",
  "OwnerID": 583,
  "WorkerIDs": [ 585 ],
  "CollaboratorIDs": [ 584 ],
  "ViewerIDs": [ 584 ],
  "CompletedRate": 0,
  "Files": "430. GT Tam ly hoc su pham dai hoc.chm:/2016/201711141508104127.chm",
  "SendEmail": false
}
```

* **Response**:


```json
{
  "ID": 9,
  "TaskID": 0,
  "Order": 1,
  "Level": 1,
  "IsOK": true
}
```
* **Note For Response:** TaskID: Id của công việc cha