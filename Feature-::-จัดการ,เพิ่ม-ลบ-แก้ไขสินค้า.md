<br>

## Service Flow
- เพิ่ม
![](https://i.imgsafe.org/96/962e75eccf.jpeg)
- แก้ไข
![](https://i.imgsafe.org/96/96756b197f.jpeg)
- ลบ
![](https://i.imgsafe.org/96/966b6bdca8.jpeg)



## UI Sample

1. กดที่เมนู "จัดการสินค้า" บนหน้า<br>

2. กดปุ่ม "เพิ่มสินค้าใหม่"<br>

3. กรอกข้อมูลแล้วกดยืนยัน<br>

![](https://i.imgsafe.org/96/9635750061.png)

## Input and Output

### เพิ่มสินค้า
input: <br>
เป็นการส่งค่าจากแบบฟอร์มเข้าไป
**```POST product/product/save```**

### อัพเดทสินค้า
input: <br>
เป็นการส่งค่าจากแบบฟอร์มเข้าไป
**```PUT /product/product/{id}```**


### ลบสินค้า
```DELETE /product/product/{id}```<br>


### ดีงข้อมูลสินค้าทั้งหมด
```GET /product/product```<br>

```java
[
    {
        "id": 1,
        "detail": "Dellicious",
        "name" : "Cake",
        "quantity": 150,
        "price": 50,
        "img": "xxx.com"
    },
    {
        "id": 2,
        "detail": "Very Dellicious",
        "name" : "Icecream",
        "quantity": 150,
        "price": 50,
        "img": "xxx.com"
    },
]
```
### ดีงข้อมูลสินค้าที่ต้องการ
```GET /product/product/{id}```<br>

```java
[
    {
        "id": 1,
        "detail": "Dellicious",
        "name" : "Cake",
        "quantity": 150,
        "price": 50,
        "img": "xxx.com"
    },
]
```
<br>

## Service
  * [Product Service](https://github.com/sumrid/soa2019_group7/wiki/Services#product-service)

