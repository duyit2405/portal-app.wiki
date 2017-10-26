**Request**

* **Method**: GET
* **URL**: /api/Organization/GetOrganizationTreeDetails/1?includeUser=true
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/Organization/GetOrganizationTreeDetails/1?includeUser=true
* **Header:**

     Authorization:Bearer {access_token}

* **Description**: Lấy danh sách nhân viên theo phòng ban

Dành cho 4 đối tượng: Chủ trì, chuận bị, khách mời, người tham gia

* **Note For Response:**

**Parameter URL**: N/A 


* **Response**:

```json
{
  "BusinessEntityID": 1,
  "Code": "MBF",
  "DisplayName": "MobiFone8",
  "Avatar": "/app/img/default_department_avatar.png",
  "Name": "MobiFone8",
  "SubOrganizationDetails": [
   {
      "BusinessEntityID": 6,
      "Code": "MBFBT",
      "Acronym": "MBF BÌNH THUẬN",
      "DisplayName": "MobiFone Bình Thuận",
      "Avatar": "/app/img/default_department_avatar.png",
      "Name": "MobiFone Bình Thuận",
      "ManagerDetail": {
        "BusinessEntityID": 369,
        "DisplayName": "Nguyễn Hữu Tân",
        "Avatar": "/app/img/default_avatar.jpeg",
        "OrganizationID": 6,
        "Email": "tan.nguyen@mobifone.vn",
        "MobilePhone": "01212816868",
        "Status": 0
      },
      "MemberDetails": [
        {
          "BusinessEntityID": 377,
          "DisplayName": "Vũ Đạt",
          "Avatar": "/app/img/default_avatar.jpeg",
          "OrganizationID": 6,
          "Email": "vudat0603@gmail.com",
          "MobilePhone": "0908292333",
          "Status": 0
        }
      ]
    }
  ],
  "MemberDetails": [
    {
      "BusinessEntityID": 21,
      "DisplayName": "Administrator",
      "Avatar": "/Download/avatar/12790/1970/21.jpg?1450319236086",
      "OrganizationID": 1,
      "LastName": "user",
      "FirstName": "admin",
      "Email": "admin.user@gmail.com",
      "MobilePhone": "0934051395",
      "Status": 0
    }
  ]
}
```