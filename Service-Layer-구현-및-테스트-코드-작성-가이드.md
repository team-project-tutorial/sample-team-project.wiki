Step 2: Service Layer 구현 및 테스트
===

## 목표

- 게시판 Application의 서비스 계층에서 요청 처리를 위해 필요한 여러 작업을 하나의 단위로 묶는 방법을 학습해요
- 테스트를 통해 검증하는 과정을 학습해요

---

## 요구 사항

- 게시글 서비스 생성 및 조회 비즈니스 로직을 구현해 보세요
- 비지니스 로직 성격에 맞는 적절한 Transaction을 적용해 보세요
- @ExtendWith(MockitoExtension.class)를 이용하여 서비스 계층을 검증하기 위한 테스트를 작성해 보세요

---

## TODO, 구현 기능 목록

### **1. 게시글 Service 설계 및 구현**
- [ ] `BoardService` 구현
  - [ ] 게시글 생성 : (`createBoard`)
    - [ ] 요청 객체 정의
    - [ ] 응답 객체 정의
    - [ ] 게시글 생성 로직 구현: 요청 객체를 Board Entity로 변환 후 `BoardRepository`를 이용한 저장
    - [ ] 게시글 생성 후 Board Entity를 응답 객체로 변환
  - [ ] 게시글 단건 조회 로직 (`getBoardById`)
    - [ ] 요청 파라미터를 이용하여 `BoardRepository`를 통해 Board Entity를 조회하고 응답 객체로 변환 
  - [ ] 존재하지 않는 게시글 조회 시 예외 처리 (`BoardNotFoundException`) : 요청에 해당하는 게시글을 찾을 수 없습니다.

### **2. 게시글 Service 단위 테스트**
- [ ] `@ExtendWith(MockitoExtension.class)`를 사용하여 Mockito 환경 설정
- [ ] `@Mock`을 활용하여 `BoardRepository` Mocking
- [ ] `@InjectMocks`을 활용하여 테스트 대상(sut)에 Mock 객체 주입
- [ ] BDDMockito의 여러 메서드를 활용하여 Mock객체 (`BoardRepository`)의 행위 제어(Stubbing)
- [ ] `BoardService`테스트 작성
  - [ ] 게시글 생성 테스트
  - [ ] 게시글 단건 조회 테스트
  - [ ] 존재하지 않는 게시글 조회 시 예외 발생 테스트

---

## 구현 시 참고 사항

- `@Service`를 활용하여 요청 처리를 수행하는 별도의 계층으로 분리하고 Bean으로 등록해요
> 서비스 계층에 비지니스 로직을 구현하는 경우 어떤 문제가 발생할 수 있을까 고민해봐요
```text
서비스 계층에는 API, DB와 같이 외부 자원과의 연동을 담당하는 부분과 의존성을 가지는데, 
해당 계층에 구현한 로직이 의도한대로 동작하는지 검증하기 위해서는 
외부 자원과 연동하여 출력 값을 받아오거나 혹은 Mocking, Stubbing과 같은 Mock 프레임워크를 활용하여 
의존성의 행위를 직접 정의하는 방법을 통해 테스트 코드를 구성해야 해요

즉, 테스트 코드 작성이 어려운 문제가 발생할 수 있어요

따라서 서비스 계층의 비지니스 로직을 연관된 도메인 계층으로 분리 함으로써 로직과 외부 의존성을 격리할 수 있고,
외부 의존성으로 부터 격리된 도메인 계층의 비지니스 로직은 테스트 하기 쉬운 환경을 구성할 수 있어요

또한 비지니스 로직을 도메인 계층으로 분산하는 경우 의존성과의 격리 외에 아래와 같은 이점을 가질 수 있어요
1. 외부 연동부와 격리됨에 따라 테스트를 위해 외부 자원과 연동하거나 의존성의 행위를 정의하는 과정 불 필요
2. 관련 도메인이 직접 로직을 처리함에 따라 외부 계층으로 로직이 분산되지 않고, 도메인에 응집되어 유지보수성을 향상 시킬 수 있으며 무분별한 Getter 사용을 억제 할 수 있어요
```
- `BoardNotFoundException`을 구성하여 예외를 처리해요
- `@Mock`과 `@InjectMocks`를 이용하여 Service Layer의 테스트 환경을 구성할 수 있어요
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
- `BDDMockito`의 `BDDStubberImpl`에서 제공하는 여러 메서드를 활용하여 Mock객체의 행위를 제어할 수 있어요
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

## 예제 코드
> 위 TODO를 모두 구현하셨다면, 아래 작성된 예제 코드와 비교해 보세요

- [Step2 예제 코드](https://github.com/team-project-tutorial/test-code-tutorial/tree/step/2-service-layer-test)
- Branch: `step/2-service-layer-test`