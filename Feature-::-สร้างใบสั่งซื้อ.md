_*สำหรับพนักงานเท่านั้น_

## Service Flow
![](https://i.imgur.com/KmWxpaW.png)




## Input and Output
### เพิ่มใบสั่งซื้อ
input: <br>
เป็นการส่งค่าจากแบบฟอร์มเข้าไป
**```POST /bill/save```**


output:

```java
[
    {
    "report_id": "eflskj34234kljsdkf3423sfa234f",
    "report_number": 122,
    "products": [
        {"id" : 23,
        "name": "xxxxx",
        "unit_price": 45.05},
        {"id" : 23,
        "name": "xxxxx",
        "unit_price": 45.05},
        {"id" : 23,
        "name": "xxxxx",
        "unit_price": 45.05}]
    "total_price": 135.15,
    "employee_name": "Karen Clark"
    }
]
```


## Service
  * [Bill Service](https://github.com/sumrid/soa2019_group7/wiki/Services#bill-service)