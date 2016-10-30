
## Product Entity 
* 

  | Name | Type | Description |  
  |:----:|:----:|:-----------:|  
  | **id** | Long | Product id. Primary key. |  
  | **title** | String | Product title. <= 100 characters. |  
  | **description** | String | Product description. <= 500 characters. |  
  | **price** | Integer | Product price in Japanese Yen. |  
  | **img_path** | String | Path of a product image. |  

  **img_path** for user input: path in the folder "products/informal/";  
  **img_path** for db storage: path in the folder "products/formal/".  

---

## RESTful APIs Overview

(a) Create API
   1. Create A Product
      * curl -X POST http://127.0.0.1:9000/v1/products -H "Content-type: application/json" -d "{\"title\":\"book6\"}"
      * curl -X POST http://127.0.0.1:9000/v1/products -H "Content-type: application/json" -d "{\"id\":6,\"title\":\"book6\"}"

(b) Search API
   1. Get Product List
      * curl http://127.0.0.1:9000/v1/products
   2. Get A Product
      * curl -X GET http://127.0.0.1:9000/v1/products/6

(c) Update API
   1. Update A Product
      * curl -X PUT http://127.0.0.1:9000/v1/products/6 -H "Content-type: application/json" -d "{\"id\":6,\"title\":\"book6\",\"description\":\"This is book6.\",\"price\":1000,\"img_path\":\"images/6.png\"}"

(d) Delete API
   1. Delete A Product 
      * curl -X DELETE http://127.0.0.1:9000/v1/products/6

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

  * **Code:** 200 OK

  * **Content type:** json; charset = utf-8

  * **Content:** 

```json
{  
   "id" : 6,     
   "title" : "book6",   
   "description" : "",  
   "price" : null, 
   "img_path" : "" 
}
```

* **Error Response:**

  * **Code:** 400 BAD REQUEST 

  * **Content type:** json; charset = utf-8

  * **Content:** {"error":"java.lang.IllegalArgumentException: Conflict with id=6"}


### (b-1) Get Product List

* **URL**

  /v1/products

* **Method:**

  `GET`
  
* **Success Response:**

  * **Code:** 200 OK

  * **Content type:** json; charset = utf-8

  * **Content:**

```json
[
    {  
        "id" : 1,     
        "title" : "book1",   
        "description" : "This is book1.",  
        "price" : 1000,
        "img_path" : "images/1.png"  
    },
    {  
        "id" : 2,     
        "title" : "book2",   
        "description" : "This is book2.",  
        "price" : 2000,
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

  * **Code:** 200 OK

  * **Content type:** json; charset = utf-8

  * **Content:**

```json
{  
   "id" : 6,     
   "title" : "book6",   
   "description" : "",  
   "price" : null, 
   "img_path" : "" 
}
```

* **Error Response:**

  * **Code:** 400 BAD REQUEST   

  * **Content type:** json; charset = utf-8

  * **Content:** {"error":"java.lang.NullPointerException: Null content"}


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
   "price" : 1000, 
   "img_path" : "images/6.png" 
}
```
* **Success Response:**

  * **Code:** 200 OK

  * **Content type:** json; charset = utf-8

  * **Content:** 

```json
{  
   "id" : 6,     
   "title" : "book6",   
   "description" : "This is book6.",  
   "price" : 1000, 
   "img_path" : "images/6.png" 
}
```

* **Error Response:**

  * **Code:** 400 BAD REQUEST  

  * **Content type:** json; charset = utf-8

  * **Content:** {"error":"java.lang.IllegalArgumentException: Not found for id=6"}


### (d-1) Delete A Product  

* **URL**

  /v1/products/:id

* **Method:**

  `DELETE`
  
* **Success Response:**

  * **Code:** 200 OK

  * **Content type:** json; charset = utf-8

  * **Content:** {"msg":"Delete id=6 finished"}


* **Error Response:**

  * **Code:** 400 BAD REQUEST    

  * **Content type:** json; charset = utf-8

  * **Content:** {"error":"java.lang.IllegalArgumentException: Not found for id=6"}
