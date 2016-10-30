# Overview of RESTful APIs for Using "Products Service":

(a) Create API
   * create: Create One Product

(b) Search API
   * list: Get Product List
   * read: Get One Product (by id) 

(c) Update API
   * update: Update One Product 

(d) Delete API
   * delete: Delete One Product 

---
# Product Data Structure

  | Name | Type | Description | Example ({user_input} [db_storage] |
  |:----:|:----:|:-----------:|:--------------------:|
  | id | Long | Product id. Primary key. | {6} [6]  ;  {null} [automatic] |
  | title | String | Product title. <= 100 characters. | {"book6"} ["book6"] |  
  | description | String | Product description. <= 500 characters. | {"This is book6."} ["This is book6."] | 
  | price | Integer | Product price in Japanese Yen. | {1000} [1000] |
  | img_path | String | Path of a product image. | {"images/6.png"} ["images/6.png" (successful upload); "" (failed upload)] | 

  img_path for user_input: path in the folder "products/informal/";
  img_path for dg_storage: path in the folder "products/formal/".
---

# (a) Create API

* **URL**

  /v1/products

* **Method:**

  `POST`
  
* **Request**

```json
{
   "id" : 6,    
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

# (b) Search API

## 全ての商品データを取得する

* **URL**

  /v1/items

* **Method:**

  `GET`
  
* **Success Response:**

  * **Code:** 200

  * **Content type:** json; charset = utf-8

  * **Content:**

```json
{"allitems" : [
    {  
        "id" : "1",   
        "image" : "商品画像1",  
        "title" : "タイトル1",   
        "description" : "商品データの説明1",  
        "price" : "価格1"  
    },
    {  
        "id" : "2",   
        "image" : "商品画像2",  
        "title" : "タイトル2",   
        "description" : "商品データの説明2",  
        "price" : "価格2"  
    },
   ︙
  ]
}
```

## ある商品データを取得する

* **URL**

  /v1/items/:id

* **Method:**

  `GET`
  
* **Success Response:**

  * **Code:** 200

  * **Content type:** json; charset = utf-8

  * **Content:**

```json
{  
   "id" : "1",   
   "image" : "商品画像",  
   "title" : "タイトル",   
   "description" : "商品データの説明",  
   "price" : "価格"  
 }
```

* **Error Response:**

  * **Code:** 404 NOT FOUND  

  * **Content:** { error : "id doesn't exist" }

# (c)商品データを変更する  

## ある商品データを変更する  

上記の「ある商品データを取得する」を行ってから以下を行う。

* **URL**

  /v1/items/:id

* **Method:**

  `PUT`
  
* **Request**

```json
{  
   "image" : "商品画像",  
   "title" : "タイトル",   
   "description" : "商品データの説明",  
   "price" : "価格"  
 }
```
* **Success Response:**

  * **Code:** 200

  * **Content type:** json; charset = utf-8

  * **Content:** 

```json
{  
   "id" : "1",   
   "image" : "商品画像",  
   "title" : "タイトル",   
   "description" : "商品データの説明",  
   "price" : "価格"  
 }
```

* **Error Response:**

  * **Code:** 404 NOT FOUND  

  * **Content:** { error : "id doesn't exist" }

# (d)商品データを削除する  

## ある商品データを削除する  

上記の「ある商品データを取得する」を行ってから以下を行う。

* **URL**

  /v1/items/:id

* **Method:**

  `DELETE`
  
* **Success Response:**

  * **Code:** 200
