**Request**

* **Method**: POST
* **URL**: /token
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/token
* **Header:**

    Authorization: Bearer {access token}
* **Description**: Bình luận ý tưởng
* **Note For Response:**

**Parameter URL**: N/A 

**Data POST**
{
  "ID":"",
  "Content":"<p>abc</p>",
  "IdeaID":"2",
  "ParentID":5,
  "Level":2
}

```json
client_id=846adf3d-946c-4f7b-9369-0abea6a6b1d0&client_secret=8c459d21-0913-4375-aaf0-c7c7b51cd766&grant_type=password&username={username}&password={password}

```

* **Response**:

```json
{
  "ID": 7,
  "IdeaID": 2,
  "Content": "<p>abbbc</p><hr><p><br></p>",
  "CreatedTime": "2017-10-05T07:47:13.413+07:00",
  "LastModified": "2017-10-05T07:47:13.413+07:00",
  "TotalLike": 0,
  "Level": 1,
  "Order": 5
}
```