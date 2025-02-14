# 목표
> - **코딩 컨벤션의 필요성**에 대한 이해
> - **Google**에서 제시하는 **코딩 컨벤션 가이드** 확인
> - **Google**에서 제공하는 **코딩 컨벤션 설정** 파일을 **IntelliJ에 적용**시켜 **코드 작성 시점**에 **코딩 컨벤션을 준수하는 코드를 작성**할 수 있는 환경 구성

---
# Google Java Style Guide
**3. Source code는 다음과 같은 순서로 구성 되어야 한다.**
> 1. 라이센스, 저작권 정보 
> 2. Package 구문 
> 3. Import 구문 
> 4. 하나만 존재하는 최상위 클래스

**3.4.2. 클래스 본문 순서**
> 클래스의 **메서드, 멤버들간의 순서**를 정하는 반드시 지켜야 하는 **규칙은 없음**.
> - 단, 유지보수자가 질문을 받았을 때 설명할 수 있어야 하는 **논리적 순서에 따라 구성**
> - 즉, **신규 메서드**들이 클래스 **끝에 습관적으로 추가**되는 것은 **논리적 순서가 아닌** 시간적인 순서

**3.4.2.1. 오버로드된 메서드들의 순서**
> 클래스에 여러 **생성자 또는 동일한 이름**을 가진 여러 함수들이 있는 경우, 이들 사이에는 **다른 코드 없이 순차적**으로 위치

**4.1.1. 중괄호가 생략 가능한 구문의 괄호 명시**
> if, else, for, do, while 등, **하나의 문**으로 표현되어 **중괄호 생략이 가능한 경우**에도 **중괄호를 명시**

**K&R 스타일의 중괄호 표기**
> - 여는 중괄호 앞에 줄 바꿈이 없음 
> - 여는 중괄호 뒤에 줄 바꿈
> - 닫는 중괄호 앞에 줄 바꿈
> - 닫는 중괄호 뒤에 줄 바꿈 
> 	- 중괄호 뒤에 else 혹은 ','가 오는 경우 줄 바꿈 없음
```java
return () -> {
    while (condition()) {  
        method();  
    }  
};  
  
return new MyClass() {  
    @Override public void method() {  
        if (condition()) {  
            try {  
                something();  
            } catch (ProblemException e) {  
                recover();  
            }  
        } else if (otherCondition()) {  
            somethingElse();  
        } else {  
            lastThing();  
        }  
    };  
}
```

**4.1.3 간결하게 표현하는 빈 블록**
> 다중 블록 명령문의 일부가 아닌 경우 문자나 줄 바꿈 없이 열린 직후 닫을 수 있음
> 
```java
// 간결한 빈블록 허용
void doNothing() {}  
  
// 마찬가지로 허용  
void doNothingElse() {  
}  
  
// 허용되지 않음: 멀티 블럭 구문에서는 간결한 빈 블럭을 사용할 수 없음  
try {  
    doSomething();  
} catch (Exception e) {}
```

4.5 **개행**
> - **줄 바꿈**에 대한 **정확한 기준은 없음**
> - **줄 바꿈**의 가장 큰 **의도**는 **행 제한(100 or 120)**을 **넘지 않기 위해서**임
> - **행 제한**을 **넘지 않는 경우**에도 작성자의 **의도**에 따라 **줄 바꿈 가능**
> - **줄 바꿈**의 **목적**은 **깨끗한 코드를 작성**하는 것에 있으며, 줄 수를 줄이는데 있지 않음

5.2.1. **패키지 이름**
> **패키지명**은 **연속된 소문자 단어**로 구성
```java
com.example.deepspcae // 허용
com.example.deepSpace // 허용하지 않음
com.example.deep_space // 허용하지 않음
```

5.2.2. **클래스 이름**
> **UpperCamelCase**에 따라 클래스 이름을 명명
> - **클래스 이름**은 전형적으로 **명사 혹은 명사구**로 표현
> - **인터페이스 이름**은 **명사 혹은 명사구**로 표현할 수 있으며 (e.g. List), **가끔 형용사 혹은 형용사구**로 표현할 수 있다. (e.g. Readable)

5.2.3. **함수&메소드 이름**
> **lowerCamelCase**에 따라 함수 이름을 명명
> - **함수** 이름은 전형적으로 동작을 표현할 수 있는 **동사 혹은 동사구**로 표현 (e.g. sendMessage, stop) 
> - **테스트 메소드** g름에 대한 정확한 **명명 규칙은 없다**.
> - 단, **Junit 테스트**에서 논리적 컴포넌트를 분리시키기 위해 **`_`(언더스코어)를 이용하여 표현**할 수 있다.

5.2.4. **상수 이름**
> **CONTANT_CASE**에 따라 상수 이름을 명명
> - **모두 대문자**이며 각 단어는 **`_`(언더스코어)로 구분**
```java
// 상수
static final int NUMBER = 5;  
static final ImmutableList<String> NAMES = ImmutableList.of("Ed", "Ann");  
static final ImmutableMap<String, Integer> AGES = ImmutableMap.of("Ed", 35, "Ann", 32);  
static final Joiner COMMA_JOINER = Joiner.on(','); // Joiner가 불변이기 때문  
static final SomeMutableType[] EMPTY_ARRAY = {};  
enum SomeEnum { ENUM_CONSTANT }  
  
// 상수 아님  
static String nonFinal = "non-final";  
final String nonStatic = "non-static";  
static final Set<String> mutableCollection = new HashSet<String>();  
static final ImmutableSet<SomeMutableType> mutableElements = ImmutableSet.of(mutable);
static final ImmutableMap<String, SomeMutableType> mutableValues = ImmutableMap.of("Ed", mutableInstance, "Ann", mutableInstance2);  
static final Logger logger = Logger.getLogger(MyClass.getName());  
static final String[] nonEmptyArray = {"these", "can", "change"};
```

**5.2.5. 상수가 아닌 필드의 이름**
> **상수가 아닌 필드**의 이름은 **lowerCamelCase**로 명명
> - **명사 혹은 명사구**로 표현한다. (e.g., computedValues, index)

5.2.6 **파라미터 이름**
> **파라미터 이름**은 **lowerCamelCase**로 명명 
> - 단, **public 메서드**에서 **한개의 문자를 가진 파라미터**는 **피해야** 한다. (e.g., String a)

5.3. **정의된 단어들에 대한 카멜 케이스**

| 산문 형태                   | 맞음                                  | 틀림                |     |
| ----------------------- | ----------------------------------- | ----------------- | --- |
| "XML HTTP request"      | HxmlHttpRequest                     | XMLHTTPRequest    |     |
| "new customer ID"       | newCustomerId                       | newCustomerID     |     |
| "inner stopwat”         | innerStopwatch                      | innerStopWatch    |     |
| "supports IPv6 on iOS?" | supportsIpv6OnIos                   | supportsIPv6OnIOS |     |
| "YouTube importer"      | YouTubeImporter, YoutubeImporter, * |                   |     |

## 참조 URL
- https://google.github.io/styleguide/javaguide.html
- https://naver.github.io/hackday-conventions-java/
- https://github.com/google/styleguide

