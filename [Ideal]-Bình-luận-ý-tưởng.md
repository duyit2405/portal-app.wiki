**Request**

* **Method**: POST
* **URL**: /api/IdeaComment/CommentOnIdea
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/IdeaComment/CommentOnIdea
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
{  
   ID: "",
   Content: "<p>ABC</p>", 
   IdeaID: "2", 
   ParentID: 5, 
   Level: 2
}

```

* **Response**:

```json
{
  "ID": 8,
  "IdeaID": 2,
  "Content": "<p>ABC</p>",
  "CreatedTime": "2017-10-05T10:38:24+07:00",
  "LastModified": "2017-10-05T10:38:24+07:00",
  "TotalLike": 0,
  "Level": 2,
  "Order": 5
}
```