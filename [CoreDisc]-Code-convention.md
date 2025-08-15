https://google.github.io/styleguide/javaguide.html

기본적인 코드 컨벤션은 구글 자바 스타일 가이드를 따른다.

### 1 패키지 구조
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