<br>

## Service Flow
![](https://i.imgsafe.org/96/968f0390d7.jpeg)

## UI Sample
หน้าจอหลักรวบรวมข้อมูลสถิติการขาย,ยอดเงินต่างๆไว้ในหน้าหลักของ manager<br>

![](https://i.imgsafe.org/96/969262ee91.png)

## Input and Output

-    ดึงข้อมูลสต็อกสินค้า
```GET /manager/dashboard```<br>

**Result=OK<br>**

```
Response
แสดงข้อมูลสถิติต่างๆบนหน้าจอ
```
**Result=Fail<br>**
```
Response
แสดง error พบข้อผิดพลาด
```
<br>


## Service
  * [Report Service](https://github.com/sumrid/soa2019_group7/wiki/Services#report-service)