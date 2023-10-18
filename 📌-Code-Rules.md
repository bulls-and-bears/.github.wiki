### 🎶 Java Code Convention

[네이버 자바 컨벤션](https://naver.github.io/hackday-conventions-java) 을 따른다.

- `Formatter` 적용 : [naver-intellij-formatter.xml](https://github.com/naver/hackday-conventions-java/blob/master/rule-config/naver-intellij-formatter.xml)
- `Actions on Save` 설정
- `Checkstyle` 설정 :[naver-checkstyle-rules.xml](https://github.com/naver/hackday-conventions-java/blob/master/rule-config/naver-checkstyle-rules.xml)

<br/>

### 🎶 Clean Code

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
