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

***

-    เพิ่มรายการสินค้าใหม่ลงระบบ
```POST /manager/product/add/save```<br>

**Result=OK<br>**

```
Response
เพิ่มสินค้าในระบบเรียบร้อย
```
**Result=Fail<br>**
```
Response
ทำรายการไม่สำเร็จ เกิดข้อผิดพลาด
```

***
-    ลบสินค้าออกจากระบบ
```DELETE /manager/product/:id```<br>

**Result=OK<br>**

```
Response
ลบข้อมูลเรียบร้อย
```
**Result=Fail<br>**
```
Response
ลบไม่สำเร็จ เกิดข้อผิดพลาด
```

## Service
  * [Product Service](https://github.com/sumrid/soa2019_group7/wiki/Services#product-service)

