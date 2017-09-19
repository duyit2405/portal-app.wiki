**Request**

* **Method**: POST
* **URL**: /token
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/token
* **Header:**

    Content-Type: application/x-www-form-urlencoded

* **Description**:

API dùng để access và refresh token    

* **Tài khoản có thể tích hợp:**    

    username: nguyenphuc  
    pass:123456   

    username: manager   
    pass: 123456   

* **Note For Response:**

- avatar: dành cho hình to ngoài cùng của tin tức. Nếu value = "/app/img/default_avatar.jpeg" là dành cho default nếu không có hình. Nếu có hình sẽ có map url rõ ràng.

**Parameter URL**: N/A 

**Data POST**

```json
client_id=846adf3d-946c-4f7b-9369-0abea6a6b1d0&client_secret=8c459d21-0913-4375-aaf0-c7c7b51cd766&grant_type=password&username={username}&password={password}

```

* **Response**:

```json
{
"access_token" : _UlgnHYKC-FHY5jOI6OkEk8-0_R96TAnxm4LLnB9_p5WDn-ucgl8Z4TjR5xCKy5338jyExIa0pzEuil6CK28mAtLO7hvOg_NdFaTpSPYqZkB9E3iEQ0_tByi6qsZTg-AwKF50_WlyG-nVdrLOWi-CC8JaFjY2SPp6QENkJZ--8aMig-5diD93rOSZKMsv8P06LDspHHChWgr9b7j-pBOhyV7TKX_MebECVhsZazHugKQ7VN70PWRbTPyFu0QQfSqbisY6UvlKlbOAx8gG_R2Mj3Xx3xZ9MSuvwL0AfKFqZdTZPs25nEkjVeWWx1uQkuVFYQ0V-QPaF0g78AnXjb_HJFILPGUYoVFQVO6qFJtdC6fAekEFPjMjrUrxEXmbp1E20lflo1lzSIehCD_yc82TVw7-YR27erQ4Jg_nZB35Yf1F7NINMiKUqCEENP4MMoi0ckdn8pV55tebKMo9oQ24EFzVE-lQLJI2xAAcir3tH9psgJSnPo0CwlnXv5_3YGdNKuEFUCURBqnFm_AqDp_4_y-trTjkCmuwx5mWqmYdYu6SXMRT5t0dcfgE7j9624U-G3yLjY793IaKErO4wEH7wzEJbLhAK3eNkXeStm2Tz0,
"token_type" : bearer,
"expires_in" : 28799,
"refresh_token" : 1ebcf30e-6db9-4cd9-8b30-a7b040c3ce15,
"userName" : adminuser,
"displayName" : Administrator,
"BusinessEntityID" : 21,
"avatar" : /app/img/default_avatar.jpeg,
"organizationID" : 1,
".issued" : Mon, 18 Sep 2017 08:27:16 GMT,
".expires" : Mon, 18 Sep 2017 16:27:16 GMT
}
```