## Service Flow
*ผู้ใช้ต้องลงทะเบียน และเข้าสู่ระบบแล้ว

![Imgur](https://i.imgur.com/Fp0hvAT.png)

## Input and Output

-    ดึงข้อมูลสต๊อกทั้งหมด
```GET /stock```<br>

**Result=OK<br>**

```
Response
แสดงรายการสต๊อกทั้งหมด
```
**Result=Fail<br>**
```
Response
พบข้อผิดพลาด หรือ ไม่พบข้อมูล
```

***

-    เพิ่มรายการสต๊อกใหม่ลงระบบ
```POST /stock/save```<br>

**Result=OK<br>**

```
Response
เพิ่มสต๊อกใหม่ในระบบเรียบร้อย
```
**Result=Fail<br>**
```
Response
ทำรายการไม่สำเร็จ เกิดข้อผิดพลาด
```
***


## Service
  * [Stock Service](https://github.com/sumrid/soa2019_group7/wiki/Services#stock-service)

