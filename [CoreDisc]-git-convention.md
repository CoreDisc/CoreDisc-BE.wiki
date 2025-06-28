
<html>
<body>
<!--StartFragment--><h2>Commit Type 정의</h2>

타입 | 설명
-- | --
feat | 새로운 기능 추가
fix | 버그 수정
docs | 문서 수정 (README, 주석 등)
style | 코드 스타일 변경 (포맷, 세미콜론 등)
refactor | 리팩토링 (기능 변화 없음)
test | 테스트 코드 추가 / 수정
chore | 빌드 설정, 패키지 관리 등 기타 작업
perf | 성능 개선
ci | CI/CD 설정 변경
build | 빌드 관련 파일 수정 (예: Gradle)
revert | 이전 커밋 되돌리기



<hr>
<h2> 메시지 예시</h2>
<pre><code class="language-bash">feat(user): 회원 프로필 조회 API 추가
fix(jwt): 토큰 만료 시간 오류 수정
docs: 사용자 API 명세 추가
refactor(user): 로직 분리 및 유틸 메서드 추출
style: 코드 정렬 및 불필요한 공백 제거
test(user): 회원가입 테스트 케이스 추가
chore: .gitignore 설정 추가

</code></pre>

```  <type>(scope): <subject> ```

- type : 커밋의 종류

- scope (optional) : 영향 받는 모듈 or 기능

- subject : 커밋의 간단한 설명

<hr>
<h2>💡 커밋 메시지 작성 팁</h2>
<ul>
<li>
<p>동사는 현재 시제로 작성 ex) 추가, 수정</p>
</li>
<li>
<p>50자 이내로 간결하게</p>
</li>
<li>
<p>필요시 본문에 상세 설명 추가</p>
<pre><code class="language-bash">feat(post): 게시글 등록 기능 구현

- 제목, 내용, 작성자 정보 입력받아 저장
- PostRepository.save() 사용

</code></pre>
</li>
</ul>
<!-- notionvc: 65850da8-ccf6-46cc-a6c0-f0f62968f672 --><!--EndFragment-->
</body>
</html>


---

# Branch Guideline

- **main브랜치(배포용)**
- **develop 브랜치(개발용)**
- **feature/#이슈번호(각자 기능 개발할 때 생성할 브랜치 이름 양식)**
- 각자 브랜치 생성 후 develop 브랜치에 merge하고 실제 배포는 main 브랜치에서 진행한다.
- 브랜치 이름은 이슈 번호로 지정한다.
