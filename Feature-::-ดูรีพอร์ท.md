<br>

## Service Flow
*ผู้ใช้ต้องลงทะเบียน และเข้าสู่ระบบแล้ว

![Imgur](https://i.imgur.com/xFtU421.png)

## Input and Output
* ```GET /reports```

Output:<br>

```java
[
  {
    "id": "eflskj34234kljsdkf3423sfa234f",
    "date": "2019-05-04",
    "bestSeller": "Candy",
    "lowInventory": "Chocolate",
    "income": 18000,
    "profit": 10000
    
  },
{
    "id": "eflskj34234kljsdkf3423sfarty",
    "date": "2019-05-04",
    "bestSeller": "Chocolate",
    "lowInventory": "Candy",
    "income": 18000,
    "profit": 10000
    
  },
  
]
```
* ```GET /reports/<id>```

Output:

```java
{
    "id": "eflskj34234kljsdkf3423sfa234f",
    "date": "2019-05-04",
    "bestSeller": "Candy",
    "lowInventory": "Chocolate",
    "income": 18000,
    "profit": 10000
    
  }
```

## Service
  * [Report Service](https://github.com/sumrid/soa2019_group7/wiki/Services#report-service)

