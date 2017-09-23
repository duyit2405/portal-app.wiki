**Request**

* **Method**: GET
* **URL**: /api/News/GetNewsByOrganization/{organizationId}?from=0&count=4&status=1
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/News/GetNewsByOrganization/{organizationId}?from=0&count=4&status=1
* **Header:**
    Authorization: Bearer {access token}

* **Description**: Lấy danh sách tin mới của tin tức đơn vị  nhóm theo chủ đề

* **Note For Response:**

**Parameter URL**: N/A 


* **Response**:

```json

[
  [
    {
      "ID": 194,
      "Title": "MOBIFONE TỈNH LÂM ĐỒNG CHÀO ĐÓN CỬA HÀNG BÁN LẺ THỨ 6 TẠI ĐỨC TRỌNG",
      "Description": "Sáng ngày 11/7, MobiFone tỉnh Lâm Đồng đã tưng bừng khai trương cửa hàng bán lẻ thứ 6 tại Trung tâm Thị trấn Liên Nghĩa, Huyện Đức Trọng.",
      "Status": 1,
      "CoverUrl": "/2016/201707121613452498.jpg",
      "CreatedTime": "2017-07-12T16:35:15.437+07:00",
      "LastModified": "2017-07-12T16:35:15.437+07:00",
      "PublishedDate": "2017-07-12T16:10:17+07:00",
      "TotalRead": 75,
      "TotalLike": 0,
      "Liked": false,
      "AuthorDetail": {
        "BusinessEntityID": 546,
        "DisplayName": "Trần Thị Huyền Trang"
      },
      "EditorID": 546,
      "TopicDetail": {
        "ID": 1,
        "Name": "Tin sản xuất kinh doanh",
        "OrganizationID": 0,
        "OrganizationDetail": {
          "BusinessEntityID": 1,
          "DisplayName": "MobiFone8"
        },
        "LastModified": "0001-01-01T00:00:00+07:00",
        "AuthorID": 21,
        "Order": 1,
        "Status": 0
      }
    },
    {
      "ID": 186,
      "Title": "Tiến độ thi đua SXKD 3 tháng cuối năm_Tuần 51",
      "Description": "",
      "Status": 1,
      "CoverUrl": "/2016/201612281431106923.png",
      "CreatedTime": "2016-12-28T14:31:18.097+07:00",
      "LastModified": "2016-12-28T14:31:18.097+07:00",
      "PublishedDate": "2016-12-28T14:31:08+07:00",
      "TotalRead": 155,
      "TotalLike": 0,
      "Liked": false,
      "AuthorDetail": {
        "BusinessEntityID": 546,
        "DisplayName": "Trần Thị Huyền Trang"
      },
      "EditorID": 546,
      "TopicDetail": {
        "ID": 1,
        "Name": "Tin sản xuất kinh doanh",
        "OrganizationID": 0,
        "OrganizationDetail": {
          "BusinessEntityID": 1,
          "DisplayName": "MobiFone8"
        },
        "LastModified": "0001-01-01T00:00:00+07:00",
        "AuthorID": 21,
        "Order": 1,
        "Status": 0
      }
    },
    {
      "ID": 185,
      "Title": "Tiến độ thi đua SXKD 3 tháng cuối năm_Tuần 50",
      "Description": "",
      "Status": 1,
      "CoverUrl": "/2016/201612281430373044.png",
      "CreatedTime": "2016-12-28T14:30:46.347+07:00",
      "LastModified": "2016-12-28T14:30:46.347+07:00",
      "PublishedDate": "2016-12-28T14:29:05+07:00",
      "TotalRead": 24,
      "TotalLike": 0,
      "Liked": false,
      "AuthorDetail": {
        "BusinessEntityID": 546,
        "DisplayName": "Trần Thị Huyền Trang"
      },
      "EditorID": 546,
      "TopicDetail": {
        "ID": 1,
        "Name": "Tin sản xuất kinh doanh",
        "OrganizationID": 0,
        "OrganizationDetail": {
          "BusinessEntityID": 1,
          "DisplayName": "MobiFone8"
        },
        "LastModified": "0001-01-01T00:00:00+07:00",
        "AuthorID": 21,
        "Order": 1,
        "Status": 0
      }
    },
    {
      "ID": 184,
      "Title": "Tiến độ thi đua SXKD 3 tháng cuối năm_Tuần 49",
      "Description": "",
      "Status": 1,
      "CoverUrl": "/2016/201612121652419875.png",
      "CreatedTime": "2016-12-12T16:52:50.13+07:00",
      "LastModified": "2016-12-12T16:52:50.13+07:00",
      "PublishedDate": "2016-12-12T16:52:32+07:00",
      "TotalRead": 80,
      "TotalLike": 0,
      "Liked": false,
      "AuthorDetail": {
        "BusinessEntityID": 546,
        "DisplayName": "Trần Thị Huyền Trang"
      },
      "EditorID": 546,
      "TopicDetail": {
        "ID": 1,
        "Name": "Tin sản xuất kinh doanh",
        "OrganizationID": 0,
        "OrganizationDetail": {
          "BusinessEntityID": 1,
          "DisplayName": "MobiFone8"
        },
        "LastModified": "0001-01-01T00:00:00+07:00",
        "AuthorID": 21,
        "Order": 1,
        "Status": 0
      }
    }
  ],
  [
    {
      "ID": 190,
      "Title": "THÁNG 2 – THÁNG KHỞI ĐỘNG ĐỂ BỨT PHÁ CỦA MOBIFONE LÂM ĐỒNG",
      "Description": "Tháng 2 đã rời đi nhường chỗ cho tháng 3 tỏa sáng nhưng liệu tháng 3 có thể giữ được tinh thần “máu lửa” trong chuỗi các hoạt động tưng bừng của MobiFone Lâm Đồng như tháng 2 đã từng ???",
      "Status": 1,
      "CoverUrl": "/2016/201706191519579505.jpg",
      "CreatedTime": "2017-03-09T11:30:26.737+07:00",
      "LastModified": "2017-06-19T15:20:05.653+07:00",
      "PublishedDate": "2017-03-09T11:14:44+07:00",
      "TotalRead": 197,
      "TotalLike": 0,
      "Liked": false,
      "AuthorDetail": {
        "BusinessEntityID": 546,
        "DisplayName": "Trần Thị Huyền Trang"
      },
      "EditorID": 546,
      "TopicDetail": {
        "ID": 2,
        "Name": "Tin nội bộ",
        "OrganizationID": 0,
        "OrganizationDetail": {
          "BusinessEntityID": 1,
          "DisplayName": "MobiFone8"
        },
        "LastModified": "0001-01-01T00:00:00+07:00",
        "AuthorID": 21,
        "Order": 2,
        "Status": 0
      }
    },
    {
      "ID": 188,
      "Title": "Hội thao 2017 - Mạnh hơn – Nhanh hơn – Cao hơn – Tốt hơn",
      "Description": "Rực rỡ một ngày mưa",
      "Status": 1,
      "CoverUrl": "/2016/201706191525196959.jpg",
      "CreatedTime": "2017-01-17T16:21:09.373+07:00",
      "LastModified": "2017-06-19T15:25:22.797+07:00",
      "PublishedDate": "2017-01-17T15:55:50+07:00",
      "TotalRead": 227,
      "TotalLike": 0,
      "Liked": false,
      "AuthorDetail": {
        "BusinessEntityID": 546,
        "DisplayName": "Trần Thị Huyền Trang"
      },
      "EditorID": 546,
      "TopicDetail": {
        "ID": 2,
        "Name": "Tin nội bộ",
        "OrganizationID": 0,
        "OrganizationDetail": {
          "BusinessEntityID": 1,
          "DisplayName": "MobiFone8"
        },
        "LastModified": "0001-01-01T00:00:00+07:00",
        "AuthorID": 21,
        "Order": 2,
        "Status": 0
      }
    },
    {
      "ID": 187,
      "Title": "Công ty 8 tổ chức Hội nghị Tổng kết công tác SXKD năm 2016",
      "Description": "Sáng ngày 26/12/2016, tại Khách sạn Aurora – Biên Hòa – Đồng Nai đã diễn ra Hội nghị tổng kết năm 2016 của Công ty Dịch vụ MobiFone Khu vực 8. ",
      "Status": 1,
      "CoverUrl": "file:///C:\\Users\\ADMIN\\AppData\\Local\\Temp\\msohtmlclip1\\01\\clip_image005.jpg",
      "CreatedTime": "2016-12-28T14:42:08.927+07:00",
      "LastModified": "2016-12-28T14:42:08.927+07:00",
      "PublishedDate": "2016-12-28T14:33:10+07:00",
      "TotalRead": 145,
      "TotalLike": 0,
      "Liked": false,
      "AuthorDetail": {
        "BusinessEntityID": 546,
        "DisplayName": "Trần Thị Huyền Trang"
      },
      "EditorID": 546,
      "TopicDetail": {
        "ID": 2,
        "Name": "Tin nội bộ",
        "OrganizationID": 0,
        "OrganizationDetail": {
          "BusinessEntityID": 1,
          "DisplayName": "MobiFone8"
        },
        "LastModified": "0001-01-01T00:00:00+07:00",
        "AuthorID": 21,
        "Order": 2,
        "Status": 0
      }
    },
    {
      "ID": 183,
      "Title": "Bảng vàng Nhân viên xuất sắc tháng 11/2016",
      "Description": "",
      "Status": 1,
      "CoverUrl": "/2016/201612091402007474.jpg",
      "CreatedTime": "2016-12-09T14:02:48.113+07:00",
      "LastModified": "2016-12-09T14:02:48.113+07:00",
      "PublishedDate": "2016-12-09T14:01:26+07:00",
      "TotalRead": 164,
      "TotalLike": 0,
      "Liked": false,
      "AuthorDetail": {
        "BusinessEntityID": 546,
        "DisplayName": "Trần Thị Huyền Trang"
      },
      "EditorID": 546,
      "TopicDetail": {
        "ID": 2,
        "Name": "Tin nội bộ",
        "OrganizationID": 0,
        "OrganizationDetail": {
          "BusinessEntityID": 1,
          "DisplayName": "MobiFone8"
        },
        "LastModified": "0001-01-01T00:00:00+07:00",
        "AuthorID": 21,
        "Order": 2,
        "Status": 0
      }
    }
  ],
  [
    {
      "ID": 193,
      "Title": "HỘI NGHỊ ĐẠI BIỂU CÔNG ĐOÀN CÔNG TY DỊCH VỤ MOBIFONE KHU VỰC 8",
      "Description": "Ngày 07/07/2017, Công đoàn Công ty Dịch vụ MobiFone Khu vực 8 đã tổ chức Hội nghị đại biểu tiến tới Đại hội VI Công đoàn Tổng Công ty Viễn thông MobiFone. ",
      "Status": 1,
      "CoverUrl": "/2016/201707101109057636.JPG",
      "CreatedTime": "2017-07-10T11:09:15.417+07:00",
      "LastModified": "2017-07-10T11:09:15.417+07:00",
      "PublishedDate": "2017-07-10T10:59:22+07:00",
      "TotalRead": 79,
      "TotalLike": 0,
      "Liked": false,
      "AuthorDetail": {
        "BusinessEntityID": 546,
        "DisplayName": "Trần Thị Huyền Trang"
      },
      "EditorID": 546,
      "TopicDetail": {
        "ID": 3,
        "Name": "Tin công đoàn - Tin khác",
        "OrganizationID": 0,
        "OrganizationDetail": {
          "BusinessEntityID": 1,
          "DisplayName": "MobiFone8"
        },
        "LastModified": "0001-01-01T00:00:00+07:00",
        "AuthorID": 21,
        "Order": 3,
        "Status": 0
      }
    },
    {
      "ID": 192,
      "Title": "NGÀY HỘI HIẾN MÁU \"NHỮNG GIỌT MÁU HỒNG HÈ 2017\"",
      "Description": "Hưởng ứng lời kêu gọi của Hội chữ thập đỏ tỉnh Đồng Nai, Công ty Dịch vụ MobiFone Khu vực 8 tổ chức ngày hiến máu “Những giọt máu hồng hè 2017” vào sáng ngày 20/06/2017. Sự hiện thu hút sự tham gia của đông đảo CB-CNV các đơn vị làm việc tại VPCT, MBF Đồng Nai, Bình Dương.",
      "Status": 1,
      "CoverUrl": "/2016/201706201639535706.jpg",
      "CreatedTime": "2017-06-20T16:40:00.547+07:00",
      "LastModified": "2017-06-20T16:40:00.547+07:00",
      "PublishedDate": "2017-06-20T16:31:06+07:00",
      "TotalRead": 57,
      "TotalLike": 0,
      "Liked": false,
      "AuthorDetail": {
        "BusinessEntityID": 546,
        "DisplayName": "Trần Thị Huyền Trang"
      },
      "EditorID": 546,
      "TopicDetail": {
        "ID": 3,
        "Name": "Tin công đoàn - Tin khác",
        "OrganizationID": 0,
        "OrganizationDetail": {
          "BusinessEntityID": 1,
          "DisplayName": "MobiFone8"
        },
        "LastModified": "0001-01-01T00:00:00+07:00",
        "AuthorID": 21,
        "Order": 3,
        "Status": 0
      }
    },
    {
      "ID": 189,
      "Title": "MOBIFONE 8 TUYỂN DỤNG",
      "Description": "",
      "Status": 1,
      "CoverUrl": "/2016/201703091033103497.jpg",
      "CreatedTime": "2017-03-09T10:33:30.033+07:00",
      "LastModified": "2017-03-09T10:33:30.033+07:00",
      "PublishedDate": "2017-03-09T10:31:16+07:00",
      "TotalRead": 344,
      "TotalLike": 0,
      "Liked": false,
      "AuthorDetail": {
        "BusinessEntityID": 546,
        "DisplayName": "Trần Thị Huyền Trang"
      },
      "EditorID": 546,
      "TopicDetail": {
        "ID": 3,
        "Name": "Tin công đoàn - Tin khác",
        "OrganizationID": 0,
        "OrganizationDetail": {
          "BusinessEntityID": 1,
          "DisplayName": "MobiFone8"
        },
        "LastModified": "0001-01-01T00:00:00+07:00",
        "AuthorID": 21,
        "Order": 3,
        "Status": 0
      }
    },
    {
      "ID": 172,
      "Title": "Kết quả chương trình \"Hỏi sốc - Đáp sung\" tháng 10/2016",
      "Description": "",
      "Status": 1,
      "CoverUrl": "/2016/201611021349369519.jpg",
      "CreatedTime": "2016-11-02T13:50:50.613+07:00",
      "LastModified": "2016-11-02T13:50:50.613+07:00",
      "PublishedDate": "2016-11-02T13:49:02+07:00",
      "TotalRead": 129,
      "TotalLike": 0,
      "Liked": false,
      "AuthorDetail": {
        "BusinessEntityID": 546,
        "DisplayName": "Trần Thị Huyền Trang"
      },
      "EditorID": 546,
      "TopicDetail": {
        "ID": 3,
        "Name": "Tin công đoàn - Tin khác",
        "OrganizationID": 0,
        "OrganizationDetail": {
          "BusinessEntityID": 1,
          "DisplayName": "MobiFone8"
        },
        "LastModified": "0001-01-01T00:00:00+07:00",
        "AuthorID": 21,
        "Order": 3,
        "Status": 0
      }
    }
  ],
  [
    {
      "ID": 178,
      "Title": "Doanh nghiệp sống sao trong thời đại số mới?",
      "Description": "",
      "Status": 1,
      "CoverUrl": "/2016/201706191526099758.jpg",
      "CreatedTime": "2016-11-28T14:17:09.757+07:00",
      "LastModified": "2017-06-19T15:26:13.057+07:00",
      "PublishedDate": "2016-11-28T14:11:44+07:00",
      "TotalRead": 133,
      "TotalLike": 0,
      "Liked": false,
      "AuthorDetail": {
        "BusinessEntityID": 546,
        "DisplayName": "Trần Thị Huyền Trang"
      },
      "EditorID": 546,
      "TopicDetail": {
        "ID": 4,
        "Name": "Thông tin cuộc sống",
        "OrganizationID": 0,
        "OrganizationDetail": {
          "BusinessEntityID": 1,
          "DisplayName": "MobiFone8"
        },
        "LastModified": "0001-01-01T00:00:00+07:00",
        "AuthorID": 21,
        "Order": 4,
        "Status": 0
      }
    },
    {
      "ID": 140,
      "Title": "Những cơ hội lớn từ sự đổi thay",
      "Description": "Hồi năm 1999 lúc mình vào đại học, gia đình mua cho chiếc Walkman. Rất vui sướng. Chiếc “người đàn ông đi bộ” này của hãng điện tử Sony, nhỏ nhắn xinh đẹp, đặt và phát được một cuốn băng cùng chiếc head phone “ích kỷ” bé bé xinh xinh đã gây sốt trên toàn cầu. Cái thời  mà nhạc phát ra từ một chiếc  ",
      "Status": 1,
      "CoverUrl": "/2016/201608081514299307.jpg",
      "CreatedTime": "2016-08-08T15:14:45.503+07:00",
      "LastModified": "2016-08-08T15:16:02.957+07:00",
      "PublishedDate": "2016-08-05T15:04:05+07:00",
      "TotalRead": 92,
      "TotalLike": 0,
      "Liked": false,
      "AuthorDetail": {
        "BusinessEntityID": 556,
        "DisplayName": "Đỗ Thị Kiều Oanh"
      },
      "EditorID": 556,
      "TopicDetail": {
        "ID": 4,
        "Name": "Thông tin cuộc sống",
        "OrganizationID": 0,
        "OrganizationDetail": {
          "BusinessEntityID": 1,
          "DisplayName": "MobiFone8"
        },
        "LastModified": "0001-01-01T00:00:00+07:00",
        "AuthorID": 21,
        "Order": 4,
        "Status": 0
      }
    },
    {
      "ID": 104,
      "Title": "Hãy chăm sóc mẹ - Tác giả Shin Kyung Sook",
      "Description": "Một cuốn sách hay về người mẹ",
      "Status": 1,
      "CoverUrl": "/2016/201607011914360234.png",
      "CreatedTime": "2016-07-01T19:14:52.883+07:00",
      "LastModified": "2016-07-01T19:15:21.55+07:00",
      "PublishedDate": "2016-06-28T19:14:21+07:00",
      "TotalRead": 38,
      "TotalLike": 0,
      "Liked": false,
      "AuthorDetail": {
        "BusinessEntityID": 21,
        "DisplayName": "Administrator"
      },
      "EditorID": 21,
      "TopicDetail": {
        "ID": 4,
        "Name": "Thông tin cuộc sống",
        "OrganizationID": 0,
        "OrganizationDetail": {
          "BusinessEntityID": 1,
          "DisplayName": "MobiFone8"
        },
        "LastModified": "0001-01-01T00:00:00+07:00",
        "AuthorID": 21,
        "Order": 4,
        "Status": 0
      }
    },
    {
      "ID": 82,
      "Title": "CHIẾC CÂN TẾ NHỊ",
      "Description": "Trong hội thảo về chương trình giảm béo có những gian hàng giới thiệu đủ các loại cân đặc biệt đối với những người quá khổ. Ai tham dự cũng phải leo lên cân thử.",
      "Status": 1,
      "CoverUrl": "/2016/201605190933536678.jpg",
      "CreatedTime": "2016-05-19T09:34:44.103+07:00",
      "LastModified": "2016-05-19T09:34:44.103+07:00",
      "PublishedDate": "2016-05-18T09:33:11+07:00",
      "TotalRead": 23,
      "TotalLike": 0,
      "Liked": false,
      "AuthorDetail": {
        "BusinessEntityID": 21,
        "DisplayName": "Administrator"
      },
      "EditorID": 21,
      "TopicDetail": {
        "ID": 4,
        "Name": "Thông tin cuộc sống",
        "OrganizationID": 0,
        "OrganizationDetail": {
          "BusinessEntityID": 1,
          "DisplayName": "MobiFone8"
        },
        "LastModified": "0001-01-01T00:00:00+07:00",
        "AuthorID": 21,
        "Order": 4,
        "Status": 0
      }
    }
  ]
]

```