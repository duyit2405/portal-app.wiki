**Request**

* **Method**: POST
* **URL**: /api/Survey/AddOptionToQuestion
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Survey/AddOptionToQuestion
* **Note For URL:** 

* **Header:**

  Authorization:Bearer {access_token}

* **Description**: API thêm một option cho câu trả lời (lúc câu hỏi cho phép thêm option)


* **Note For Response:**


**Parameter URL**: N/A 
* **Post Data**: N/A
```json
{
  "ID": 8,
  "Content": "Tùy chọn được thêm"
}
```
* **Response**: Respone trả về Id của option

```json
23
```