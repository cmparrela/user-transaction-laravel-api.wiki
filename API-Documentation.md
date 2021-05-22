
# User Transaction



## Indices

* [Transaction](#transaction)

  * [Create](#1-create)

* [User](#user)

  * [Create](#1-create-1)
  * [Delete](#2-delete)
  * [Get all](#3-get-all)
  * [Show](#4-show)
  * [Update](#5-update)


--------


## Transaction



### 1. Create



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost/transactions
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Accept | application/json |  |
| Content-Type | application/json |  |



***Body:***

```js        
{
    "value": 10,
    "payer": 1,
    "payee": 2
}
```



## User



### 1. Create



***Endpoint:***

```bash
Method: POST
Type: RAW
URL: http://localhost/users
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Accept | application/json |  |
| Content-Type | application/json |  |



***Body:***

```js        
{
   "name": "Fulano",
   "cpf_cnpj": "18371727143",
   "email": "fulano@gmail.com",
   "password": "$2y$10$/dOxSBZYS/w.0a65YzWg3.ANB0lNBywjE6jNdukz/YJDbYADG/HpO"
}
```



### 2. Delete



***Endpoint:***

```bash
Method: DELETE
Type: 
URL: http://localhost/users/3
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Accept | application/json |  |



### 3. Get all



***Endpoint:***

```bash
Method: GET
Type: 
URL: http://localhost/users
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Accept | application/json |  |



### 4. Show



***Endpoint:***

```bash
Method: GET
Type: 
URL: http://localhost/users/3
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Accept | application/json |  |



### 5. Update



***Endpoint:***

```bash
Method: PUT
Type: URLENCODED
URL: http://localhost/users/2
```


***Headers:***

| Key | Value | Description |
| --- | ------|-------------|
| Accept | application/json |  |
| Content-Type | application/json |  |



***Body:***


| Key | Value | Description |
| --- | ------|-------------|
| name | Ciclano |  |
| cpf_cnpj | 25827485446 |  |
| type | shop |  |



---
[Back to top](#user-transaction)