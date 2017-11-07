**Request**

* **Method**: GET
* **URL**: /api/Survey/GetSurveyByID?id=7
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Survey/GetSurveyByID?id=7
* **Note For URL:**

* **Header:**

  Authorization:Bearer {access_token}

* **Description**: API Lấy chi tiết khảo sát


* **Note For Response:**


**Parameter URL**: N/A 
* **Post Data**: N/A


* **Response**: Respone trả về Id của khảo sát

```json
{
  "ID": 7,
  "Title": "Danh sách",
  "Deadline": "2017-11-09T00:00:00+07:00",
  "Author": {
    "BusinessEntityID": 583,
    "DisplayName": "Phúc Nguyễn",
    "Avatar": "/Download/avatar/1037/2116/583.gif?1508656682851"
  },
  "Questions": [
    {
      "ID": 8,
      "Content": "<p>Nội dung câu hỏi&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</p>",
      "CanOtherPeopleCreateOption": true,
      "IsMultipleChoice": true,
      "SurveyOptions": [
        {
          "ID": 19,
          "Content": "Option 1",
          "Voted": false,
          "NumberOfVote": 0
        },
        {
          "ID": 20,
          "Content": "Option 2",
          "Voted": false,
          "NumberOfVote": 0
        }
      ]
    },
    {
      "ID": 9,
      "Content": "Câu hỏi 2",
      "CanOtherPeopleCreateOption": false,
      "IsMultipleChoice": false,
      "SurveyOptions": [
        {
          "ID": 21,
          "Content": "Option",
          "Voted": false,
          "NumberOfVote": 0
        },
        {
          "ID": 22,
          "Content": "Option",
          "Voted": false,
          "NumberOfVote": 0
        }
      ]
    }
  ],
  "Viewers": [
    {
      "DisplayName": "Cao Xuân Quyết",
      "BusinessEntityID": 310,
      "Avatar": "/app/img/default_avatar.jpeg",
      "ViewOnly": true
    },
    {
      "DisplayName": "Đoàn Thị Diệu  Hiền",
      "BusinessEntityID": 330,
      "Avatar": "/app/img/default_avatar.jpeg",
      "ViewOnly": true
    },
    {
      "DisplayName": "Bùi Thị Mai Hoa",
      "BusinessEntityID": 344,
      "Avatar": "/app/img/default_avatar.jpeg",
      "ViewOnly": false
    },
    {
      "DisplayName": "Bùi Thức Mai",
      "BusinessEntityID": 346,
      "Avatar": "/app/img/default_avatar.jpeg",
      "ViewOnly": false
    },
    {
      "DisplayName": "Phúc Nguyễn",
      "BusinessEntityID": 583,
      "Avatar": "/Download/avatar/1037/2116/583.gif?1508656682851",
      "ViewOnly": false
    }
  ]
}
```