1. Database 이름, Table 이름

![dbName](https://user-images.githubusercontent.com/53421417/85837221-bc656c00-b7d2-11ea-9bc5-fb7cd724f6b4.JPG)

2. data.sql에 미리 생성한 10개의 product

2-1 eclipse


2-2 workbench

3. Main URL: http://localhost:9090/api/v1

4. API Method

- Create/Add(POST): create new product

 POST http://localhost:9090/api/v1/products

- Retrieve/Get (GET):
 Get full list of products: http://localhost: 9090/api/v1/products


 Get details of products with id=N: http://localhost:8080/api/v1/products/{id}


 Fetch all products of a category:
http://localhost:9090/api/v1/products/category/{category}


- Update (PUT): modify values of product with id=N
 PUT http://localhost: 9090/api/v1/products/{id}


- Delete (DELETE): delete product with id=N
 DELETE http://localhost:9090/api/v1/products/{id}


Spring Boot의 actuator를 활용하여 Products REST API에 대한 URL Mapping 정보를 캡
쳐해서 보여라.