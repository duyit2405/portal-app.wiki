**Request**

* **Method**: POST
* **URL**: /api/Survey/AddQuestionToSurvey
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Survey/AddQuestionToSurvey
* **Note For URL:** 

* **Header:**

  Authorization:Bearer {access_token}

* **Description**: Thêm một câu hỏi vào khảo sát

* **Note For Response:**


**Parameter URL**: N/A 
* **Post Data**: N/A
```json
{
"ID": 6,
  "index": 2,
  "Content": "<p>Nội dung câu hỏi</p>",
  "Options": [
    {
      "Content": "Option 1"
    },
    {
      "Content": "Option 2"
    }
  ],
  "IsMultipleChoice": true,
  "CanOtherPeopleCreateOption": true
}
```
* **Response**: 
