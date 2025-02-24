Step 3: Prsentation Layer 구현 및 테스트
===

## 목표
- Controller 계층을 통해 요청을 수신하고 응답을 반환하는 방법을 학습해요
- @SpringBootTest, @WebMvcTest를 이용하여 Controller 계층에 대한 테스트 코드를 작성하고 검증하는 과정을 학습해요

## 요구 사항
- 게시글 생성 및 조회 API를 제공하는 `BoardController`를 구현해 보세요
- @RestController와 @PostMapping/@GetMapping을 이용해서 API 성격에 맞는 적절한 Http Method를 구성해 보세요
- @AutowiredMockMvc를 이용하여 작성된 Controller에 대한 테스트 코드를 작성하고 동작을 검증해 보세요

## TODO, 구현 기능 목록

### **1. 게시글 Controller 설계 및 구현**
- [ ] `BoardController` 구현
  - [ ] 게시글 생성 API : (`createBoard`)
    - [ ] @PostMapping을 이용한 게시글 생성 API Http Method 적용
    - [ ] @RequestBody를 이용한 게시글 생성 요청 데이터 수신에 필요한 Annotation 적용
    - [ ] 응답 반환
  - [ ] `게시글 생성 API` 테스트 구현
    - [ ]
    