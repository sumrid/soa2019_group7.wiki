_*สำหรับผู้จัดการเท่านั้น_

## Service Flow
![Imgur](https://i.imgur.com/oYeAtzf.png)

## UI Flow Sample
![](https://i.imgsafe.org/96/96d1c093a5.png)

## Input and Output
### เพิ่มพนักงาน
เป็นการส่งค่าจากแบบฟอร์มเข้าไป
**```POST /manage/employee```**

### เรียกดูรายชื่อพนักงานทั้งหมด<br>
* **```GET /manage/employee```**

output:

```java
[
    {
        "id": "ec1463a70246407c830dcdb7a7d12039",
        "name": "Leanne Graham",
        "username": "Bret",
        "email": "Sincere@april.biz",
        "address": "7/65 Bangkok 10170"
        "role": "manager"
    },
    {
        "id": "f57a278c362d4aab863b66bcfa82fd6f",
        "name": "Leanne Graham",
        "username": "Bret",
        "email": "Sincere@april.biz",
        "address": "12/868 Bangkok 10170"
        "role": "employee"
    },
]
```

### เรียกดูข้อมูลแบบรายคน
* **```GET /manage/employee/<id>```**

_ตัวอย่าง_  ```GET /users/6e204d75a4ad474c9b4b77bfcd74eb08```

output:<br>
```java
{
    "id": "6e204d75a4ad474c9b4b77bfcd74eb08",
    "name": "Leanne gordon",
    "username": "mynameLean",
    "email": "extends@abstract.com",
    "address": "48/445 Bangkok 10140"
    "role": "employee"
}
```

### ลบข้อมูลพนักงาน
* **```DELETE /manage/employee/<id>```**


## Service
  * [User Service](https://github.com/sumrid/soa2019_group7/wiki/Services#user-service)