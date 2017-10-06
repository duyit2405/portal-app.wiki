**Request**

* **Method**: GET
* **URL**: /api/UserProfile/GetUserProfileByID/
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/UserProfile/GetUserProfileByID/
* **Header:**

    Authorization: Bearer {access token}

* **Description**: Lấy thông tin profile của một user

**Parameter URL**: N/A 

* **Response**:

```json
{
  "BusinessEntityID": 21,
  "DisplayName": "Administrator",
  "Avatar": "/Download/avatar/12790/1970/21.jpg?1450319236086",
  "OrganizationName": "MobiFone8",
  "OrganizationID": 1,
  "LastName": "user",
  "FirstName": "admin",
  "Email": "admin.user@gmail.com",
  "Position": {
    "ID": 6,
    "Name": "Chuyên viên",
    "Status": 0,
    "LastModified": "2016-10-05T22:11:14.707+07:00",
    "CreatedTime": "2016-10-05T22:11:14.707+07:00"
  },
  "MobilePhone": "0934051395",
  "Status": 0
}
```> 