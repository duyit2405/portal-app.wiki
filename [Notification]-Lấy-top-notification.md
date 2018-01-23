**Request**

* **Method**: GET
* **URL**: /api/UserProfile/GetLastNotifications?Top={top}
* **FULL URL WITH SERVER**: http://vsn.thenhan.com/api/UserProfile/GetLastNotifications?Top={top}
* **Header:**

    Authorization: Bearer {access token}

* **Description**: API Lấy top notification
Các loại notification tương ứng (thuộc tính Type) theo thứ tự từ 0 là:
        News,
      *   SpendingNews,
*         Comment,
*         ReplyComment,
*         LikeComment,
*         LikeDiscussion,
*         Discussion,
*         NewTasks,
*         NewReport,
*         NewTransferRequest,
*         AcceptTransferRequest,
*         RejectTransferRequest,
*         NewEndingRequest,
*         WorkerTask,
*         CollaboratorTask,
*         EditTask,
*         EndTask,
*         EventRegister,
*         NewMeeting,
*         CalendarRegister,
*         AcceptCalendarRegister,
*         RejectCalendarRegister,
*         Idea,
*         CommentIdea,
*         ReplyCommentIdea
**Parameter URL**: N/A 

* **Response**:

```json
[
  {
    "ObjectID": 2207,
    "InfoID": 2207,
    "Type": 20,
    "CountSender": 1,
    "Data": "2018-01-23T22:31:27.313 583 Phúc Nguyễn",
    "IsNew": 1,
    "Name": "sss"
  },
  {
    "ObjectID": 50,
    "InfoID": 50,
    "Type": 7,
    "CountSender": 1,
    "Data": "2018-01-16T10:09:46.440 583 Phúc Nguyễn",
    "IsNew": 1,
    "Name": "cv con 16"
  },
  {
    "ObjectID": 45,
    "InfoID": 49,
    "Type": 12,
    "CountSender": 1,
    "Data": "2018-01-16T10:00:23.367 583 Phúc Nguyễn",
    "IsNew": 1,
    "Name": "cv 16"
  },
  {
    "ObjectID": 45,
    "InfoID": 49,
    "Type": 8,
    "CountSender": 1,
    "Data": "2018-01-16T10:00:23.350 583 Phúc Nguyễn",
    "IsNew": 1,
    "Name": "cv 16"
  },
  {
    "ObjectID": 38,
    "InfoID": 40,
    "Type": 8,
    "CountSender": 1,
    "Data": "2018-01-10T18:18:20.407 583 Phúc Nguyễn",
    "IsNew": 1,
    "Name": "CV"
  },
  {
    "ObjectID": 37,
    "InfoID": 39,
    "Type": 8,
    "CountSender": 1,
    "Data": "2018-01-10T07:52:14.910 583 Phúc Nguyễn",
    "IsNew": 1,
    "Name": "CV"
  },
  {
    "ObjectID": 40,
    "InfoID": 36,
    "Type": 9,
    "CountSender": 1,
    "Data": "2018-01-09T22:07:45.443 585 Manager",
    "IsNew": 1,
    "Name": "dâđa"
  },
  {
    "ObjectID": 28,
    "InfoID": 41,
    "Type": 12,
    "CountSender": 1,
    "Data": "2018-01-08T23:30:08.757 583 Phúc Nguyễn",
    "IsNew": 1,
    "Name": "CV"
  },
  {
    "ObjectID": 28,
    "InfoID": 41,
    "Type": 8,
    "CountSender": 1,
    "Data": "2018-01-08T23:30:08.740 583 Phúc Nguyễn",
    "IsNew": 1,
    "Name": "CV"
  },
  {
    "ObjectID": 24,
    "InfoID": 44,
    "Type": 12,
    "CountSender": 1,
    "Data": "2018-01-06T16:06:50.563 585 Manager",
    "IsNew": 1,
    "Name": "tesst"
  },
  {
    "ObjectID": 22,
    "InfoID": 44,
    "Type": 12,
    "CountSender": 1,
    "Data": "2018-01-06T15:48:33.737 585 Manager",
    "IsNew": 1,
    "Name": "tesst"
  },
  {
    "ObjectID": 23,
    "InfoID": 44,
    "Type": 12,
    "CountSender": 1,
    "Data": "2018-01-06T15:48:33.723 585 Manager",
    "IsNew": 1,
    "Name": "tesst"
  },
  {
    "ObjectID": 43,
    "InfoID": 43,
    "Type": 7,
    "CountSender": 1,
    "Data": "2018-01-05T01:44:29.857 583 Phúc Nguyễn",
    "IsNew": 1,
    "Name": "tiêu đề"
  },
  {
    "ObjectID": 39,
    "InfoID": 35,
    "Type": 9,
    "CountSender": 1,
    "Data": "2018-01-05T01:43:43.413 583 Phúc Nguyễn",
    "IsNew": 1,
    "Name": "ssdsd"
  },
  {
    "ObjectID": 39,
    "InfoID": 39,
    "Type": 7,
    "CountSender": 1,
    "Data": "2018-01-03T19:36:49.687 583 Phúc Nguyễn",
    "IsNew": 1,
    "Name": "CV"
  },
  {
    "ObjectID": 38,
    "InfoID": 38,
    "Type": 7,
    "CountSender": 1,
    "Data": "2018-01-03T19:26:18.723 583 Phúc Nguyễn",
    "IsNew": 1,
    "Name": "Công việc"
  },
  {
    "ObjectID": 37,
    "InfoID": 37,
    "Type": 7,
    "CountSender": 1,
    "Data": "2018-01-03T19:24:30.807 583 Phúc Nguyễn",
    "IsNew": 1,
    "Name": "Công việc"
  },
  {
    "ObjectID": 36,
    "InfoID": 36,
    "Type": 7,
    "CountSender": 1,
    "Data": "2018-01-01T15:34:26.010 583 Phúc Nguyễn",
    "IsNew": 1,
    "Name": "dâđa"
  },
  {
    "ObjectID": 34,
    "InfoID": 34,
    "Type": 7,
    "CountSender": 1,
    "Data": "2018-01-01T15:29:09.517 585 Manager",
    "IsNew": 1,
    "Name": "CV 1.1"
  },
  {
    "ObjectID": 33,
    "InfoID": 33,
    "Type": 7,
    "CountSender": 1,
    "Data": "2018-01-01T15:28:23.653 585 Manager",
    "IsNew": 1,
    "Name": "CV 1.1"
  }
]
```