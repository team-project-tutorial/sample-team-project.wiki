주문 서비스 개발
===
## 요구 사항
- 아래 주문 DDL을 통해 객체와 테이블의 관계를 JPA Entity로 표현하세요
- 각 컬럼의 특성에 따른 제약 사항 및 도메인 로직을 구성하세요
- 사용자 주문 관련 서비스를 제공하는 micro-service를 설계하고 구현하세요

```sql
CREATE TYPE order_status AS ENUM ('ACCEPTED', 'SHIPPED');

CREATE TABLE p_orders (
    id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL, -- 주문서 이름
    total_price NUMERIC(10, 2) NOT NULL, -- 총 주문 금액
    status order_status NOT NULL, -- 주문 상태
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE order_items (
    id UUID PRIMARY KEY,
    order_id UUID NOT NULL, -- 주문 번호
    product_id UUID NOT NULL, -- 상품 번호
    price NUMERIC(10,2) NOT NULL, -- 주문 상품 금액
    quantity INT NOT NULL, -- 주문 수량
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

```

---
## TODO

### 주문 생성 API 개발
#### 1. 주문 도메인 설계
- [ ] 제약 사항
  - 주문서 이름은 주문 주문 상품명을 이용해서 생성하세요
    - 주문 상품 품목이 1개인 경우: `스타벅스 키프티콘`
    - 주문 상품 품목이 1개 이상인 경우: `스타벅스 기프티콘 외 n건`
  - 주문 생성 시 초기 상태는 ACCEPTED(접수)로 설정하세요
  - 주문의 총 주문 금액은 서비스 로직에서 계산하는 것이 아닌 주문 상품 도메인에게 요청하세요
  - 주문 생성 시 각 주문 상품의 총 금액을 합산하여 적용하세요
  - 주문 상품 목록 필드는 `일급 컬렉션`을 적용하세요
  - 주문 총액이 3만원 이상인 경우만 주문 가능하도록 제한 사항을 적용하세요

#### 2. 주문 상품 도메인 설계
- [ ] 제약 사항
  - [ ] 주문 상품의 수량은 0개 또는 음수 일 수 없어요
  - [ ] 주문 상품의 가격은 0원 또는 음수 일 수 없어요
  - [ ] 상품의 변경으로 부터 주문 상품은 영향을 받지 않도록 구성하세요.
  - [ ] 주문 상품의 변경이 상품에 영향을 주지 않도록 구성하세요.

#### 3. 주문 생성 Service 구현
- [ ] 주문 생성 요청 객체 정의
- [ ] 주문 생성 로직 구현
- [ ] 주문 생성 시 FeignClient를 이용하여 주문 상품 생성에 필요한 상품 정보 조회
- [ ] 주문 시 주문 상품에 해당하는 재고 감소를 상품 마이크로 서비스에게 전달 

#### 4. 주문 생성 Controller 구현
- [ ] API path 정의
- [ ] 응답 반환 : 201 CREATED

---
### 주문 취소 API 구현
#### 1. 주문 취소 Service 구현
#### 2. 주문 취소 Controller 구현
 