<br>

## Service Flow
![](https://i.imgsafe.org/96/962e75eccf.jpeg)


## UI Sample

1. กดที่เมนู "จัดการสินค้า" บนหน้า<br>

2. กดปุ่ม "เพิ่มสินค้าใหม่"<br>

3. กรอกข้อมูลแล้วกดยืนยัน<br>

![](https://i.imgsafe.org/96/9635750061.png)

## Input and Output

-    ดึงข้อมูลรายการสินค้าทั้งหมดในระบบ
```GET /manager/product```<br>

**Result=OK<br>**

```
Response
แสดงรายการสินค้าทั้งหมด
```
**Result=Fail<br>**
```
Response
พบข้อผิดพลาด หรือ ไม่พบข้อมูล
```

## Service
  * [Product Service](https://github.com/sumrid/soa2019_group7/wiki/Services#product-service)

