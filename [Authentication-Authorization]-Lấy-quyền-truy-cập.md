**Request**

* **Method**: GET
* **URL**: /api/UserProfile/GetCurrentUserPermission   
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/UserProfile/GetCurrentUserPermission   
* **Header:**

    Authorization: Bearer {access token}

* **Description**:

API Lấy danh sách quyền truy cập vào các menu của user hiện tại nhằm hiện và ẩn các menu cho thích hợp

**Parameter URL**: N/A 

* **Response**:

```json
{
    "IsAdmin": true,
    "IsManager": false,
    "NewsPermissions": [
        0,
        1,
        2,
        3
    ],
    "DiscussionPermissions": [
        0,
        1,
        2,
        3,
        4,
        5,
        6
    ],
    "TaskPermissions": [
        0,
        1,
        2
    ],
    "MeetingPermissions": [
        0,
        1,
        2,
        3,
        4
    ],
    "CalendarPermissions": [
        0,
        1
    ]
}
```