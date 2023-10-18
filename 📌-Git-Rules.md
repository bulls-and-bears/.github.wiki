### 🎶 Git Commit Message Convention

__type__

- `feat` : 새로운 기능
- `fix` : 버그 수정
- `docs` : 문서 추가/수정
- `test` : 테스트 추가/수정
- `build` : 빌드 업무 수정, 패키지 매니저 수정
- `refactor` : 코드 리팩토링
- `chore` : 중요하지 않은 변경(코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우, …)

__subject__

- 한글로 작성한다.
- 제목은 50자를 넘기지 않는다.
- 마침표를 붙이지 않는다.

<br/>

### 🎶 Git Branch Naming

`NINETY-xx--feature-기능명`

---

github-flow 전략을 따른다.

`main`이라는 주 브랜치 하나만 운영

- 새로운 기능을 만들기 위해서는 `main`에서 피쳐 브랜치를 만들어서 작업하고, 며칠 내로 PR을 올려 코드리뷰를 받는다.
- PR이 올라감과 동시에 Github Action을 통해 PR에 대한 테스트와 코드 품질 분석 자동으로 실행된다. 테스트가 성공하는 것을 확인 후, PR 작성자는 원하는 시점에 Merge버튼을 눌러 PR을 운영과 스테이지 환경에 동시에 배포한다.
