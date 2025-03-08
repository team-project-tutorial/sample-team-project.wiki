상품 서비스 개발
===
## 요구 사항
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

===
## TODO
- [ ] 상품 등록 API 개발
  - [ ] 상품 테이블 설계
  - [ ] 상품 도메인 설계
  |필드|타입|설명|
  |------|---|---|
  |id|UUID|상품 식별자|
  |name|String|상품명|
  |price|BigDecimal|상품 가격|
  |stock|int|상품 재고|
  |created_at|LocalDateTime|생성일시|
  |updated_at|LocalDateTime|수정일시|
  - [ ] 제약 사항
    - 상품명으로 식별 가능 해야 합니다.(Unique 제약 조건을 적용해 보세요)
    - 상품 재고는 음수 일 수 없습니다. (원시 타입 포장 객체로 응집도를 높혀보세요)
    - 상품 가격은 20만원을 초과할 수 없습니다. (원시 타입 포장 객체로 응집도를 높혀보세요)
  - [ ] 상품 Repository 정의
  - [ ] 상품 생성 Service 구현
    - [ ] 상품 생성 요청 정의
      |필드|타입|설명|
      |------|---|---|
      |name|String|상품명|
      |price|BigDecimal|상품 가격|
      |stock|int|상품 재고|
  - [ ] 상품 Controller 구현
    - API : POST /api/products
    - Response Http Status : 201 CREATED
- [ ] 상품 단건 조회 API 개발
  - [ ] 상품 조회 Service 구현
    - [ ] 상품 조희 응답 정의
      |필드|타입|설명|
      |------|---|---|
      |id|UUID|상품 식별자|
      |name|String|상품명|
      |price|BigDecimal|상품 가격|
      |stock|int|상품 재고|
      |createdAt|LocalDateTime|생성일시|