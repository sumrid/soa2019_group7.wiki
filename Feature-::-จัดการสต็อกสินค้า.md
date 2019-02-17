<br>

## Service Flow
![](https://i.imgsafe.org/93/933d1214c4.jpeg)


## UI Sample<br>

1. คลิกที่เมนูของการจัดการสต็อกสินค้า<br>

2. กดที่ปุ่ม "ลงบันทึกใหม่"<br>

![](https://i.imgsafe.org/93/934a54c69f.png)


## Input and Output

-    ดึงข้อมูลสต็อกสินค้า
```GET /manager/stocks```<br>

**Result=OK<br>**

```
Response
แสดงรายการสต็อกทั้งหมดบนหน้าจอ
```
**Result=Fail<br>**
```
Response
พบข้อผิดพลาด หรือ ไม่พบข้อมูล
```
<br>

***

-    เพิ่มรายการสต็อกใหม่
```GET /manager/stocks```<br>

**Result=OK<br>**

```
Response
บันทึกข้อมูลเรียบร้อย
```
**Result=Fail<br>**
```
Response
บันทึกข้อมูลไม่สำเร็จ เกิดข้อผิดพลาด
```

## Service
  * [Stock Service](https://github.com/sumrid/soa2019_group7/wiki/Services#stock-service)
