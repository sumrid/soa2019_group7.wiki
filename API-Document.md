# POS System
This is a api document for pos system  

### Security
**petstore_auth**  

|oauth2|*OAuth 2.0*|
|---|---|
|Authorization URL|http://petstore.swagger.io/oauth/dialog|
|Flow|implicit|
|**Scopes**||
|write:pets|modify pets in your account|
|read:pets|read your pets|

**api_key**  

|apiKey|*API Key*|
|---|---|
|Name|api_key|
|In|header|

---
### /report/reports

#### GET
##### Summary:

Get all reports

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | successful operation | [ [Report](#report) ] |
---
### /stock/stocks

#### GET
##### Summary:

Get all Stocks

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [ [Stock](#stock) ] |

#### POST
##### Summary:

Create stock

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body |  | Yes | [Stock](#stock) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | Stock created | [ [Stock](#stock) ] |
---
### /stock/stocks/{id}

#### GET
##### Summary:

Get stock By id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer (int) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [Stock](#stock) |

#### PUT
##### Summary:

update stock by id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer (int) |
| body | body | Stock object | Yes | [Stock](#stock) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [Stock](#stock) |
| 404 | Stock not found |  |

#### DELETE
##### Summary:

Delete stock by giving id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer (int) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
| 404 | Stock not found |
---
### /bill/bills

#### GET
##### Summary:

Get all bills

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | successful operation | [ [Bill](#bill) ] |

#### POST
##### Summary:

Create bill

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | Created bill object | Yes | [Bill](#bill) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | Bill created | [Bill](#bill) |
---
### /bill/bills/{id}

#### GET
##### Summary:

Get bill by ID

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer (long) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | successful operation | [Bill](#bill) |
| 404 | Bill not found |  |

#### PUT
##### Summary:

Update bill

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer (long) |
| body | body |  | Yes | [Bill](#bill) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | update bill success | [Bill](#bill) |
| 400 | bill not found |  |

#### DELETE
##### Summary:

Delete bill by id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer (long) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 200 | OK |
---
### /bill/bills/name/{username}

#### GET
##### Summary:

find bill by username

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| username | path |  | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [ [Bill](#bill) ] |
---
### /bill/bills/date/{date}

#### GET
##### Summary:

Find bill by date

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| date | path | Date formate 'yyy-MM-dd' or 'today' | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [ [Bill](#bill) ] |
---
### /bill/bills/company/{companyName}

#### GET
##### Summary:

Find bill by company name

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| companyName | path |  | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [ [Bill](#bill) ] |
---
### /product/product

#### GET
##### Summary:

Get all products

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [ [Product](#product) ] |
---
### /product/product/save

#### POST
##### Summary:

Create new product

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body |  | Yes | [Product](#product) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 201 | Product created | [Product](#product) |
---
### /product/product/{id}

#### GET
##### Summary:

Get product By id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer (long) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [Product](#product) |
| 404 | Product not found |  |

#### PUT
##### Summary:

Update product by id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer (long) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [Product](#product) |
| 404 | Product not found |  |

#### DELETE
##### Summary:

Delete product by id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer (long) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [Product](#product) |
| 404 | Product not found |  |
---
### /product/product/upload-image

#### POST
##### Summary:

Upload product image

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| file | formData |  | Yes | file |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | string |
---
### /product/product/image/{id}

#### GET
##### Summary:

View product

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | path |  | Yes | integer (long) |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | file |
---
### /user/user

#### POST
##### Summary:

Create user

##### Description:

This can only be done by the logged in user.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | Created user object | Yes | [User](#user) |

##### Responses

| Code | Description |
| ---- | ----------- |
| default | successful operation |

### /user/user/createWithArray

#### POST
##### Summary:

Creates list of users with given input array

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | List of user object | Yes | [ [User](#user) ] |

##### Responses

| Code | Description |
| ---- | ----------- |
| default | successful operation |

### /user/user/createWithList

#### POST
##### Summary:

Creates list of users with given input array

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| body | body | List of user object | Yes | [ [User](#user) ] |

##### Responses

| Code | Description |
| ---- | ----------- |
| default | successful operation |

### /user/user/login

#### GET
##### Summary:

Logs user into the system

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| username | query | The user name for login | Yes | string |
| password | query | The password for login in clear text | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | successful operation | string |
| 400 | Invalid username/password supplied |  |

### /user/user/logout

#### GET
##### Summary:

Logs out current logged in user session

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |

##### Responses

| Code | Description |
| ---- | ----------- |
| default | successful operation |

### /user/user/{username}

#### GET
##### Summary:

Get user by user name

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| username | path | The name that needs to be fetched. Use user1 for testing. | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | successful operation | [User](#user) |
| 400 | Invalid username supplied |  |
| 404 | User not found |  |

#### PUT
##### Summary:

Updated user

##### Description:

This can only be done by the logged in user.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| username | path | name that need to be updated | Yes | string |
| body | body | Updated user object | Yes | [User](#user) |

##### Responses

| Code | Description |
| ---- | ----------- |
| 400 | Invalid user supplied |
| 404 | User not found |

#### DELETE
##### Summary:

Delete user

##### Description:

This can only be done by the logged in user.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| username | path | The name that needs to be deleted | Yes | string |

##### Responses

| Code | Description |
| ---- | ----------- |
| 400 | Invalid username supplied |
| 404 | User not found |

### Models


#### User

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | long |  | No |
| username | string |  | No |
| firstName | string |  | No |
| lastName | string |  | No |
| email | string |  | No |
| password | string |  | No |
| phone | string |  | No |
| userStatus | integer | User Status | No |

#### Stock

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | integer (int) |  | No |
| name | string |  | No |
| date_in | string |  | No |
| date_out | string |  | No |
| quantity | integer (int) |  | No |
| price | double |  | No |
| status | string |  | No |
| productId | integer (int) |  | No |

#### Report

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | integer (long) |  | No |
| date | dateTime |  | No |
| bestseller | string |  | No |
| lowInventory | string |  | No |
| income | double |  | No |
| profit | double |  | No |

#### Product

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | integer (long) |  | No |
| detail | string |  | No |
| name | string |  | No |
| price | double |  | No |
| quantity | integer |  | No |
| img | string |  | No |

#### Bill

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | long |  | No |
| date | dateTime |  | No |
| productQuantities | [ [ProductQuantity](#productquantity) ] |  | No |
| totalPrice | double |  | No |
| companyName | string |  | No |
| userName | string |  | No |

#### ProductQuantity

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | integer (long) |  | No |
| productJson | string |  | No |
| quantity | integer |  | No |

---
### Terms of service
http://swagger.io/terms/