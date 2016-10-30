
## Product Entity
---

  | Name | Type | Description |  
  |:----:|:----:|:-----------:|  
  | id | Long | 商品データのid。auto_incrementで自動生成。 |  
  | image | File | 商品データの画像。 |  
  | title | String | 商品データの名前。最大100文字。必須。 |  
  | description | String | 商品データの説明文。最大500文字。 |  
  | price | Integer | 商品データの価格 |  


id以外はNULLでもOK。すべて複数指定不可。

---


## Product Entity


  | Name | Type | Description |  
  | :----: | :----: | :-----------: |  
  | id | Long | Product id. Primary key. |  
  | title | String | Product title. <= 100 characters. |  
  | description | String | Product description. <= 500 characters. |  
  | price | Integer | Product price in Japanese Yen. |  
  | img_path | String | Path of a product image. |  

  img_path for user_input: path in the folder "products/informal/";  
  img_path for dg_storage: path in the folder "products/formal/".  

---

## RESTful APIs Overview

(a) Create API
   1. Create A Product

(b) Search API
   1. Get Product List
   2. Get A Product

(c) Update API
   1. Update A Product 

(d) Delete API
   1. Delete A Product 

---

## RESTful APIs Details

### (a-1) Create A Product

* **URL**

  /v1/products

* **Method:**

  `POST`
  
* **Request**

```json
{   
   "title" : "book6"
 }
```

* **Success Response:**

  * **Code:** 200

  * **Content type:** json; charset = utf-8

  * **Content:** 

```json
{  
   "id" : 6,     
   "title" : "book6",   
   "description" : "",  
   "price" : "", 
   "img_path" : "" 
 }
```

### (b-1) Get Product List

* **URL**

  /v1/products

* **Method:**

  `GET`
  
* **Success Response:**

  * **Code:** 200

  * **Content type:** json; charset = utf-8

  * **Content:**

```json
[
    {  
        "id" : "1",     
        "title" : "book1",   
        "description" : "This is book1.",  
        "price" : "1000",
        "img_path" : "images/1.png"  
    },
    {  
        "id" : "2",     
        "title" : "book2",   
        "description" : "This is book2.",  
        "price" : "2000",
        "img_path" : ""  
    },
   ︙
]
```

### (b-2) Get A Product

* **URL**

  /v1/products/:id

* **Method:**

  `GET`
  
* **Success Response:**

  * **Code:** 200

  * **Content type:** json; charset = utf-8

  * **Content:**

```json
{  
   "id" : 6,     
   "title" : "book6",   
   "description" : "",  
   "price" : "", 
   "img_path" : "" 
 }
```

* **Error Response:**

  * **Code:** 404 NOT FOUND  

  * **Content:** { error : "id doesn't exist" }



### (c-1) Update A Product  

* **URL**

  /v1/products/:id

* **Method:**

  `PUT`
  
* **Request**

```json
{  
   "id" : 6,     
   "title" : "book6",   
   "description" : "This is book6.",  
   "price" : "1000", 
   "img_path" : "images/6.png" 
 }
```
* **Success Response:**

  * **Code:** 200

  * **Content type:** json; charset = utf-8

  * **Content:** 

```json
{  
   "id" : 6,     
   "title" : "book6",   
   "description" : "This is book6.",  
   "price" : "1000", 
   "img_path" : "images/6.png" 
 }
```

* **Error Response:**

  * **Code:** 404 NOT FOUND  

  * **Content:** { error : "id doesn't exist" }


### (d-1) Delete A Product  

* **URL**

  /v1/products/:id

* **Method:**

  `DELETE`
  
* **Success Response:**

  * **Code:** 200

  * **Content type:** json; charset = utf-8

  * **Content:** 

```json
{  
   "msg" : "Delete id=6 finished"
}
```