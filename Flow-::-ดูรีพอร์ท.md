<br>

## Service Flow
*ผู้ใช้ต้องลงทะเบียน และเข้าสู่ระบบแล้ว

![Imgur](https://i.imgur.com/xFtU421.png)


## UI Flow Sample
### 1. 
### 2.
## 3.

## Input and Output
* ```GET /reports```

Output:<br>

```java
[
  {
    "report_id": "eflskj34234kljsdkf3423sfa234f",
    "report_number": 6342,
    "products": [
        {"id" : 23,
        "name": "xxxxx",
        "unit_price": 45.05,
        "quantity_in_stock": 186},
        {"id" : 23,
        "name": "xxxxx",
        "unit_price": 45.05,
        "quantity_in_stock": 186},
        {"id" : 23,
        "name": "xxxxx",
        "unit_price": 45.05,
        "quantity_in_stock": 186}]
  },
  {
    "report_id": "eflskj34234kljsdkf3423sfa234f",
    "report_number": 6342,
    "products": [
        {"id" : 23,
        "name": "xxxxx",
        "unit_price": 45.05,
        "quantity_in_stock": 186},
        {"id" : 23,
        "name": "xxxxx",
        "unit_price": 45.05,
        "quantity_in_stock": 186},
        {"id" : 23,
        "name": "xxxxx",
        "unit_price": 45.05,
        "quantity_in_stock": 186}]
  }
]
```
* ```GET /reports/<id>```

Output:

```java
{
    "report_id": "eflskj34234kljsdkf3423sfa234f",
    "report_number": 6342,
    "date": "2019-02-17",
    "products": [
        {"id" : 23,
        "name": "xxxxx",
        "unit_price": 45.05,
        "quantity_in_stock": 186},
        {"id" : 23,
        "name": "xxxxx",
        "unit_price": 45.05,
        "quantity_in_stock": 186},
        {"id" : 23,
        "name": "xxxxx",
        "unit_price": 45.05,
        "quantity_in_stock": 186}]
  }
```

## Service
  * [Report Service](https://github.com/sumrid/soa2019_group7/wiki/Services#report-service)

