
### 📌 Team Rules

__1. 정기회의에는 필수 참석하기__

평일: 오전 10시에는 나오기
정기회의: 화요일, 금요일
- 데일리 스탠드 업: 10:30
    - 노션에 템플릿 작성

__2. 슬랙 확인 잘 하고 확인 후 읽었다고 대답(표시)하기__

__3. 각자 맡은 할 일 잘해오기__
어느 정도까지 **스스로** 해보고 모르는게 있다면 편하게 질문

- 정확한 상황 설명하기
- 발생한 이슈에 대해서 어떠한 시도까지 해봤는지 말하기

__4. 정기 회의에 못 참여할 것 같으면 꼭 미리 말해주기__

__5. Jira에서 내가 맡은 일감, 기한 잘 보고 기한 안에 완료하도록 하기__

__6. 팀원끼리 충돌 시 다수결에 따르기 → 2:2일시 팀장은 2표__

<br/>

### 📌 Code Rules

__🎶 Java Code Convention__

[네이버 자바 컨벤션](https://naver.github.io/hackday-conventions-java) 을 따른다.

- `Formatter` 적용 : [naver-intellij-formatter.xml](https://github.com/naver/hackday-conventions-java/blob/master/rule-config/naver-intellij-formatter.xml)
- `Actions on Save` 설정
- `Checkstyle` 설정 :[naver-checkstyle-rules.xml](https://github.com/naver/hackday-conventions-java/blob/master/rule-config/naver-checkstyle-rules.xml)

<br/>

__🎶 Clean Code__

[우아한테크코스 클린코드 원칙](https://github.com/woowacourse/woowacourse-docs/blob/main/cleancode/pr_checklist.md) 을 따른다.

- 자바 코드 컨벤션을 지키면서 프로그래밍했는가?
- 한 메서드에 오직 한 단계의 들여쓰기(indent)만 허용했는가?
- `else` 예약어를 쓰지 않았는가?
- 모든 원시값과 문자열을 포장했는가?
- 콜렉션에 대해 일급 콜렉션을 적용했는가?
- 3개 이상의 인스턴스 변수를 가진 클래스를 구현하지 않았는가?
    - 가능하면 인스턴스 변수의 수를 줄이기 위해 노력한다.
- `getter/setter` 없이 구현했는가?
    - 핵심 로직을 구현하는 도메인 객체에 `getter/setter`를 쓰지 않고 구현했는가?
    - 단, `DTO`는 허용한다.
- 메서드의 인자 수를 제한했는가?
    - 4개 이상의 인자는 허용하지 않는다.
    - 3개도 가능하면 줄이기 위해 노력해본다.
- 코드 한 줄에 점`.`을 하나만 허용했는가?
    - Demeter의 법칙(”친구하고만 대화하라”)을 지켰는가?
- 메서드가 한 가지 일만 담당하도록 구현했는가?
- 클래스를 작게 유지하기 위해 노력했는가?

<br/>
<br/>

### 📌 Git Rules
__🎶 Git Commit Message Convention__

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

__🎶 Git Branch Naming__

`NINETY-xx--feature-기능명`

---

github-flow 전략을 따른다.

`main`이라는 주 브랜치 하나만 운영

- 새로운 기능을 만들기 위해서는 `main`에서 피쳐 브랜치를 만들어서 작업하고, 며칠 내로 PR을 올려 코드리뷰를 받는다.
- PR이 올라감과 동시에 Github Action을 통해 PR에 대한 테스트와 코드 품질 분석 자동으로 실행된다. 테스트가 성공하는 것을 확인 후, PR 작성자는 원하는 시점에 Merge버튼을 눌러 PR을 운영과 스테이지 환경에 동시에 배포한다.
