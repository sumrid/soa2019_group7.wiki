_*สำหรับพนักงานเท่านั้น_

## Service Flow
![](https://i.imgur.com/KmWxpaW.png)




## Input and Output
### เพิ่มใบสั่งซื้อ
input: <br>
เป็นการส่งค่าจากแบบฟอร์มเข้าไป
**```POST /bill/bills```**

### แก้ไขใบสั่งซื้อ
input: <br>
เป็นการส่งค่าจากแบบฟอร์มเข้าไป
**```PUT /bill/bills{id}```**

### ลบใบสั่งซื้อ

**```DELETE /bill/bills{id}```**

### เรียกดูใบสั่งซื้อ

**```GET /bill/bills```**
<br>
output:

```java
[
    	"productQuantities": [
	{
		"name" : "test1",
		"quantity" : 5,
		"price" : 4500,
		"productId" : 1
	}
	],
	"totalPrice" : 22500,
	"companyName" : "Test",
	"userName" : "Test",
	"date" : "2019-05-06"
	
}
]
```


## Service
  * [Bill Service](https://github.com/sumrid/soa2019_group7/wiki/Services#bill-service)