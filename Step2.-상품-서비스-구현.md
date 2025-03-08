상품 서비스 개발
===
## 요구 사항
- 아래 상품 DDL을 통해 객체와 테이블의 관계를 JPA Entity Class로 표현하세요
- 각 컬럼의 특성에 따른 제약 사항 및 도메인 로직을 구성하세요
- 상품 생성 및 상품 단건 조회를 제공하는 micro-service를 설계하고 구현하세요

```sql
CREATE TABLE p_products (
    id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    price NUMERIC(10, 2) NOT NULL,
    stock INT NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

예를 들면,
|필드|타입|설명|
|------|---|---|
|id|UUID|상품 식별자|
|name|String|상품명|
|price|BigDecimal|상품 가격|
|stock|int|상품 재고|
|created_at|LocalDateTime|생성일시|
|updated_at|LocalDateTime|수정일시|

---
## TODO
### 상품 등록 API 개발
#### 1. 상품 도메인 설계
- [ ] 제약 사항
  - 상품명으로 식별 가능 해야 합니다.(Unique 제약 조건을 적용해 보세요)
  - 상품 재고는 음수 일 수 없습니다. (원시 타입 포장 객체로 응집도를 높혀보세요)
  - 상품 가격은 20만원을 초과할 수 없습니다. (원시 타입 포장 객체로 응집도를 높혀보세요)
- [ ] 상품 Repository 정의

#### 2. 상품 생성 Service 구현
- [ ] 상품 생성 요청 객체 정의
- [ ] 상품 생성 로직 구현

|필드|타입|설명|
|------|---|---|
|name|String|상품명|
|price|BigDecimal|상품 가격|
|stock|int|상품 재고|

#### 3. 상품 생성 Controller 구현
- [ ] API path 정의 : POST /api/products
- [ ] 응답 반환 : Response Http Status : 201 CREATED



### 상품 단건 조회 API 개발
#### 1. 상품 조회 Service 구현
- [ ] 상품 조희 응답 정의

|필드|타입|설명|
|------|---|---|
|id|UUID|상품 식별자|
|name|String|상품명|
|price|BigDecimal|상품 가격|
|stock|int|상품 재고|

#### 2. 상품 조회 Controller 구현
- [ ] API path 정의 : POST /api/products/{id}
- [ ] 응답 반환 : Response Http Status : 200 OK
