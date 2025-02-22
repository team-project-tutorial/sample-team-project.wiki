## Step 2: Service Layer 구현 및 테스트

---

### 목표

> 게시판 Application의 서비스 계층에서 비즈니스 로직을 구현하고, 테스트를 통해 검증하는 과정을 학습합니다.

---

### 요구 사항

- 게시글 서비스 생성 및 조회 비즈니스 로직을 구현합니다.
- @ExtendWith(MockitoExtension.class)를 이용하여 서비스 계층을 검증하기 위한 테스트를 작성합니다.

---

### TODO, 구현 기능 목록

#### **1. 게시글 Service 설계 및 구현**
- [ ] `BoardService` 구현
  - [ ] 게시글 생성 : (`createBoard`)
    - [ ] 요청 객체 정의
    - [ ] 응답 객체 정의
    - [ ] 게시글 생성 로직 구현: 요청 객체를 Board Entity로 변환 후 `BoardRepository`를 이용한 저장
    - [ ] 게시글 생성 후 Board Entity를 응답 객체로 변환
  - [ ] 게시글 단건 조회 로직 (`getBoardById`)
    - [ ] 요청 파라미터를 이용하여 `BoardRepository`를 통해 Board Entity를 조회하고 응답 객체로 변환 
  - [ ] 존재하지 않는 게시글 조회 시 예외 처리 (`BoardNotFoundException`) : 요청에 해당하는 게시글을 찾을 수 없습니다.

#### **2. 게시글 Service 단위 테스트**
- [ ] `@ExtendWith(MockitoExtension.class)`를 사용하여 Mockito 환경 설정
- [ ] `@Mock`을 활용하여 `BoardRepository` Mocking
- [ ] `@InjectMocks`을 활용하여 테스트 대상(sut)에 Mock 객체 주입
- [ ] BDDMockito의 여러 메서드를 활용하여 Mock객체 (`BoardRepository`)의 행위 제어(Stubbing)
- [ ] `BoardService`테스트 작성
  - [ ] 게시글 생성 테스트
  - [ ] 게시글 단건 조회 테스트
  - [ ] 존재하지 않는 게시글 조회 시 예외 발생 테스트

---

### 구현 시 참고 사항

- `@Service`를 활용하여 비지니스 로직을 수행하는 서비스 계층을 분리합니다.
- `BoardNotFoundException`을 구성하여 예외를 처리합니다.
- `@Transactional`을 비니지스 로직 성격에 알맞게 적용합니다.
- `@Mock`과 `@InjectMocks`를 이용하여 Service Layer의 테스트 환경을 구성할 수 있습니다.
```java
@ExtendWith(MockitoExtension.class)
class BoardServiceTest {

	@Mock // mock 객체 선언
	private BoardRepository boardRepository;

	@InjectMocks // mock 객체 주입
	private BoardService boardService; // 테스트 대상(sut, System Under Test)
...
}
```
- `BDDMockito`의 `BDDStubberImpl`에서 제공하는 여러 메서드를 활용하여 Mock객체의 행위를 제어할 수 있습니다.
```java
    private static class BDDStubberImpl implements BDDStubber {
        private final Stubber mockitoStubber;

        public BDDStubberImpl(Stubber mockitoStubber) {
            this.mockitoStubber = mockitoStubber;
        }

        public <T> T given(T mock) {
            return (T)this.mockitoStubber.when(mock);
        }

        public BDDStubber willAnswer(Answer<?> answer) {
            return new BDDStubberImpl(this.mockitoStubber.doAnswer(answer));
        }

        public BDDStubber will(Answer<?> answer) {
            return new BDDStubberImpl(this.mockitoStubber.doAnswer(answer));
        }

        public BDDStubber willDoNothing() {
            return new BDDStubberImpl(this.mockitoStubber.doNothing());
        }

        public BDDStubber willReturn(Object toBeReturned) {
            return new BDDStubberImpl(this.mockitoStubber.doReturn(toBeReturned));
        }

        public BDDStubber willReturn(Object toBeReturned, Object... nextToBeReturned) {
            return new BDDStubberImpl(this.mockitoStubber.doReturn(toBeReturned).doReturn(nextToBeReturned));
        }

        public BDDStubber willThrow(Throwable... toBeThrown) {
            return new BDDStubberImpl(this.mockitoStubber.doThrow(toBeThrown));
        }

        public BDDStubber willThrow(Class<? extends Throwable> toBeThrown) {
            return new BDDStubberImpl(this.mockitoStubber.doThrow(toBeThrown));
        }

        public BDDStubber willThrow(Class<? extends Throwable> toBeThrown, Class<? extends Throwable>... nextToBeThrown) {
            return new BDDStubberImpl(this.mockitoStubber.doThrow(toBeThrown, nextToBeThrown));
        }

        public BDDStubber willCallRealMethod() {
            return new BDDStubberImpl(this.mockitoStubber.doCallRealMethod());
        }
    }
```
---

### 예제 코드 참고

- [참조 코드](https://github.com/team-project-tutorial/tree/step/2-service-layer-test)
- Branch: `step/2-service-layer-test`