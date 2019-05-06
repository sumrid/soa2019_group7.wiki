<br>

## Service Flow
![](https://i.imgsafe.org/93/933d1214c4.jpeg)


## UI Sample<br>

1. คลิกที่เมนูของการจัดการสต็อกสินค้า<br>

2. กดที่ปุ่ม "ลงบันทึกใหม่"<br>

![](https://i.imgsafe.org/93/934a54c69f.png)


## Input and Output

### เพิ่มสต๊อก
input: <br>
เป็นการส่งค่าจากแบบฟอร์มเข้าไป
**```POST /stock/stocks```**

### อัพเดทสต๊อก
input: <br>
เป็นการส่งค่าจากแบบฟอร์มเข้าไป
**```PUT /stock/stocks/{id}```**


### ลบสต๊อก
```DELETE /stock/stocks/{id}```<br>


### ดีงข้อมูลสต๊อกทั้งหมด
```GET /stock/stocks```<br>

```java
[
    {
        "id": 1,
        "name": "Cake",
        "date" : "2019-05-06",
        "quantity": 150,
        "price": 50,
        "productId": 1
    },
    {
        "id": 4,
        "name": "Donut",
        "date" : "2019-05-06",
        "quantity": 100,
        "price": 505,
        "productId": 5
    },
]
```
### ดีงข้อมูลสต๊อกที่ต้องการ
```GET /stock/stocks/{id}```<br>

```java
[
    {
        "id": 1,
        "name": "Cake",
        "date" : "2019-05-06",
        "quantity": 150,
        "price": 50,
        "productId": 1
    },
]
```
<br>

## Service
  * [Stock Service](https://github.com/sumrid/soa2019_group7/wiki/Services#stock-service)
