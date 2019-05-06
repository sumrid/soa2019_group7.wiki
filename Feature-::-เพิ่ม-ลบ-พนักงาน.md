_*สำหรับผู้จัดการเท่านั้น_

## Service Flow
![Imgur](https://i.imgur.com/oYeAtzf.png)

## UI Sample
![](https://i.imgsafe.org/96/96d1c093a5.png)

## Input and Output
### เพิ่มพนักงาน
เป็นการส่งค่าจากแบบฟอร์มเข้าไป
**```POST /user/user```**

### ลบข้อมูลพนักงาน
* **```DELETE /user/user/{username}```**


### แก้ไขข้อมูลพนักงาน
* **```PUT/user/user/{username}```**

### เรียกดูรายชื่อพนักงานจาก username<br>
* **```GET /user/user/{username}```**

output:

```java
[
    {
        "id": "ec1463a70246407c830dcdb7a7d12039",
        "name": "Leanne Graham",
        "username": "Bret",
        "email": "Sincere@april.biz",
        "password": "123456"
        "role": "manager"
    },
]
```



## Service
  * [User Service](https://github.com/sumrid/soa2019_group7/wiki/Services#user-service)