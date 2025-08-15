https://google.github.io/styleguide/javaguide.html

기본적인 코드 컨벤션은 구글 자바 스타일 가이드를 따른다.

### 1 패키지 구조

```
src/main/java/com/coredisc
├── presentation            # Presentation Layer: 클라이언트와 상호작용
│   ├── controller          # API Endpoints (HTTP 요청 처리)
│   └── dto                 # 데이터 전송 객체 (Request/Response)
│
├── application             # Application Layer: 유스케이스 처리
│   ├── service             # 비즈니스 로직 흐름 제어, 트랜잭션 관리
│   └── schedule            # 스케줄링 작업
│
├── domain                  # Domain Layer: 핵심 비즈니스 로직
│   ├── model               # 도메인 모델 (Entity, VO)
│   └── repository          # 데이터 영속성 인터페이스 정의
│
├── infrastructure          # Infrastructure Layer: 외부 시스템 연동, 기술 구현
│   ├── repository          # 데이터 영속성 구현체 (JPA, etc.)
│   └── aws.s3              # 외부 서비스(S3) 연동 구현
│
├── common                  # Common: 프로젝트 전반에서 사용되는 공통 모듈
│   ├── apiPayload          # 공통 API 응답 형식
│   ├── exception           # 커스텀 예외 처리
│   └── util                # 유틸리티 클래스
│
└── security                # Security: 인증/인가 관련
    ├── auth                # 인증 관련 로직
    └── jwt                 # JWT 토큰 처리
```
https://regular-snowdrop-139.notion.site/229790b4dd95802a8b25da891f7b2a36?pvs=74

---

### 2. 클래스 및 인터페이스

- **파스칼 케이스 (UpperCamelCase)** 사용
- 인터페이스는 일반적으로 `~able`, `~er` 등으로 표현

```java
java
복사편집
public class OrderService { ... }

public interface Persistable { ... }

```

---

### 3. 메서드, 변수명

- **카멜 케이스 (lowerCamelCase)** 사용
- boolean은 `is`, `has`, `can` 등으로 시작

```java
java
복사편집
private int orderCount;
private boolean isAvailable;

public void processOrder() { ... }

```

---

### 4. 상수 (static final)

- **대문자 + 언더스코어** 사용

```java
java
복사편집
private static final int MAX_RETRY_COUNT = 5;

```

---

### 5. 들여쓰기 및 공백

- **4칸 들여쓰기**
- 연산자, 쉼표 뒤에 공백
- 블록 여는 괄호는 같은 줄에 붙여쓰기

```java
java
복사편집
if (count > 0) {
    doSomething();
}
```

---

### 6. import 순서

1. Java 표준 라이브러리
2. 외부 라이브러리 (Spring, JPA 등)
3. 프로젝트 내부 패키지

> 각 그룹 사이 한 줄 공백
> 

```java
java
복사편집
import java.util.List;

import org.springframework.stereotype.Service;

import com.myproject.domain.User;

```

---

### 7. 주석

- // 단일 줄 주석은 코드 위에
- /* */ 여러 줄 주석도 위에 작성

```java
java
복사편집
// 유저 정보를 가져오는 메서드
public User getUser(Long id) { ... }

```

---