1. Database 이름, Table 이름

![dbName](https://user-images.githubusercontent.com/53421417/85837221-bc656c00-b7d2-11ea-9bc5-fb7cd724f6b4.JPG)

-이름을 나의 학번으로 설정

2. data.sql에 미리 생성한 10개의 product

![10product](https://user-images.githubusercontent.com/53421417/85844827-52eb5a80-b7de-11ea-8c65-6dd6c41b590b.JPG)


3. Main URL: http://localhost:9090/api/v1

![main](https://user-images.githubusercontent.com/53421417/85844846-567ee180-b7de-11ea-8d38-5ae0c15eb040.JPG)

main 화면 //HomeCotroller와 ProductController v1 추가 수정

4. API Method

- Create/Add(POST): create new product
 POST http://localhost:9090/api/v1/products

![post1](https://user-images.githubusercontent.com/53421417/85844849-57b00e80-b7de-11ea-9afb-bf4387c5cd76.JPG)

![getdb3](https://user-images.githubusercontent.com/53421417/85844844-55e64b00-b7de-11ea-967a-7370e97fe42e.JPG)

- 11번 '추가'를 추가함

- Retrieve/Get (GET):
 Get full list of products: http://localhost: 9090/api/v1/products

![get4full](https://user-images.githubusercontent.com/53421417/85844842-554db480-b7de-11ea-8963-2e8cfd58926e.JPG)

-products 전체 조회

 Get details of products with id=N: http://localhost:8080/api/v1/products/{id}

![get6](https://user-images.githubusercontent.com/53421417/85844843-55e64b00-b7de-11ea-890c-ac0139344ba0.JPG)

-products의 특정 id 조회

 Fetch all products of a category:
http://localhost:9090/api/v1/products/category/{category}

![cate](https://user-images.githubusercontent.com/53421417/85844832-541c8780-b7de-11ea-81ab-eaf488309ec0.JPG)

-products의 특정 category 조회

//category를 처음에는 한글로 설정을 했었는데 오류가 발생하여 이 부분부터 category의 이름을 영어로 바꾼점 양해부탁바랍니다.

- Update (PUT): modify values of product with id=N
 PUT http://localhost: 9090/api/v1/products/{id}

![put](https://user-images.githubusercontent.com/53421417/85844850-57b00e80-b7de-11ea-832f-883d0148f6f0.JPG)

-products중 특정 id의 정보 수정

- Delete (DELETE): delete product with id=N
 DELETE http://localhost:9090/api/v1/products/{id}

![delete1](https://user-images.githubusercontent.com/53421417/85844836-54b51e00-b7de-11ea-8621-50aa41cbec17.JPG)
![delete2](https://user-images.githubusercontent.com/53421417/85844838-54b51e00-b7de-11ea-9748-9853634b37b7.JPG)

-products의 특정 id를 삭제 후 get으로 수정된 화면

Spring Boot의 actuator를 활용하여 Products REST API에 대한 URL Mapping 정보를 캡
쳐해서 보여라.

![mapp1](https://user-images.githubusercontent.com/53421417/85844847-567ee180-b7de-11ea-8879-8ff041cceff0.JPG)
![mapp2](https://user-images.githubusercontent.com/53421417/85844848-57177800-b7de-11ea-8414-d701c15fb9cd.JPG)

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

이 코드를 추가 한뒤 actuator/mappings 실행 결과 처음과 끝의 코드