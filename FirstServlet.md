# FirstServlet

## 1. 초심자용 실생활 비유

`FirstServlet`은 식당의 "주문 받는 직원"과 비슷합니다.

- 브라우저가 `/first` 주소로 접속하면 손님이 카운터에 주문하러 온 것과 같습니다.
- `@WebServlet("/first")`는 "이 직원은 `/first` 손님을 담당합니다"라는 안내 표지판입니다.
- `doGet()`은 손님이 와서 기본 주문을 했을 때 실행되는 응대 방식입니다.
- `HttpServletRequest req`는 손님이 가져온 주문서입니다.
  여기에는 어떤 주소로 왔는지, 어떤 값을 같이 보냈는지 같은 정보가 들어 있습니다.
- `HttpServletResponse resp`는 직원이 손님에게 돌려주는 결과물입니다.
  여기서는 브라우저에 보여 줄 HTML 문서를 만들어서 돌려줍니다.
- `resp.setContentType("text/html; charset=UTF-8")`는 "한글이 깨지지 않게, HTML 형식으로 내보내라"는 포장 규칙입니다.
- `resp.getWriter().println(...)`은 직원이 종이에 한 줄씩 답변을 적어 손님에게 건네는 행동과 같습니다.

즉, 이 서블릿은 사용자가 `/first`로 요청하면 서버가 간단한 HTML 인사말을 직접 만들어 응답하는 가장 기본적인 예제입니다.

## 2. 중급자용 실제 일어나는 일과 의존성, 문법 특성

### 실제로 일어나는 일

1. 애플리케이션 서버(Tomcat)가 애플리케이션 시작 시 `@WebServlet("/first")`를 스캔합니다.
2. `/first` 요청이 들어오면 서블릿 컨테이너가 해당 URL을 `FirstServlet`에 매핑합니다.
3. 컨테이너는 서블릿 인스턴스를 관리하고, 요청마다 `service()`를 거쳐 HTTP 메서드에 맞는 `doGet()`을 호출합니다.
4. 개발자는 `HttpServletRequest`, `HttpServletResponse`를 통해 요청 데이터 조회와 응답 작성만 집중하면 됩니다.
5. `resp.getWriter()`가 반환한 `PrintWriter`에 문자열을 쓰면 응답 본문에 누적되고, 최종적으로 클라이언트로 전송됩니다.

### 의존성

이 파일은 주로 Jakarta Servlet API에 의존합니다.

- `jakarta.servlet.http.HttpServlet`
  HTTP 기반 서블릿의 기본 동작을 제공하는 추상 클래스입니다.
- `jakarta.servlet.http.HttpServletRequest`
  요청 정보 접근용 객체입니다.
- `jakarta.servlet.http.HttpServletResponse`
  응답 상태, 헤더, 본문 작성용 객체입니다.
- `jakarta.servlet.annotation.WebServlet`
  `web.xml` 없이 URL 매핑을 선언할 수 있게 해 주는 애너테이션입니다.
- `jakarta.servlet.ServletException`
  서블릿 처리 중 발생하는 예외를 나타냅니다.
- `java.io.IOException`
  응답 스트림 작성 중 발생 가능한 입출력 예외입니다.

실행 시점에는 보통 Tomcat 같은 WAS가 Servlet API 구현체와 생명주기 관리를 제공합니다.

### 문법 특성

- `extends HttpServlet`
  인터페이스를 직접 구현하지 않고 `HttpServlet`을 상속받아 필요한 HTTP 메서드만 오버라이드합니다.
- `@Override`
  부모 클래스의 메서드를 정확히 재정의한다는 표시입니다. 시그니처가 다르면 컴파일 단계에서 잡아줍니다.
- `protected void doGet(...) throws ServletException, IOException`
  GET 요청 전용 처리 메서드입니다.
- `resp.setContentType("text/html; charset=UTF-8")`
  MIME 타입과 문자 인코딩을 함께 지정합니다.
- `resp.getWriter().println(...)`
  문자열 기반 응답 작성입니다. 단순 예제에는 편하지만, 규모가 커지면 JSP, 템플릿 엔진, MVC 프레임워크로 분리하는 편이 일반적입니다.
- Java 텍스트 블록 `"""`
  여러 줄 문자열을 가독성 있게 작성하는 문법입니다. HTML 조각을 직접 넣을 때 줄바꿈 표현이 단순해집니다.

### 이 코드의 특징과 한계

- 장점: 동작 흐름이 단순해서 서블릿의 핵심 개념을 배우기 좋습니다.
- 한계: HTML을 자바 코드에서 직접 출력하므로 유지보수가 어렵습니다.
- 확장 시 고려사항:
  요청 파라미터 처리, 예외 처리, 공통 헤더 처리, 뷰 분리(JSP/Thymeleaf), 비즈니스 로직 분리가 필요합니다.

## 3. 면접 준비를 위한 예상 질문

### 예상 질문

1. 서블릿이 무엇이고, `HttpServlet`은 왜 상속해서 사용하나요?
2. `@WebServlet("/first")`와 `web.xml` 매핑 방식의 차이는 무엇인가요?
3. `doGet()`과 `doPost()`의 차이는 무엇인가요?
4. `HttpServletRequest`와 `HttpServletResponse`의 역할을 설명해 보세요.
5. `setContentType("text/html; charset=UTF-8")`를 설정하는 이유는 무엇인가요?
6. `resp.getWriter()`와 `resp.getOutputStream()`은 언제 구분해서 사용하나요?
7. 서블릿의 생명주기(`init`, `service`, `destroy`)를 설명해 보세요.
8. 서블릿은 멀티스레드 환경에서 어떻게 동작하고, 주의할 점은 무엇인가요?
9. 자바 코드에서 HTML을 직접 출력하는 방식의 문제점은 무엇인가요?
10. 이런 구조가 Spring MVC 같은 프레임워크와 비교해 어떤 점에서 불편한가요?

### 짧은 답변 포인트

- 서블릿은 HTTP 요청을 받아 동적으로 응답을 만드는 자바 서버 컴포넌트입니다.
- `HttpServlet`은 HTTP 메서드별 처리 구조를 이미 제공하므로 상속이 일반적입니다.
- `HttpServletRequest`는 요청 조회, `HttpServletResponse`는 응답 생성 담당입니다.
- 컨테이너가 서블릿 객체를 관리하므로 개발자는 객체를 직접 생성하지 않습니다.
- 서블릿은 기본적으로 여러 요청이 하나의 인스턴스를 공유할 수 있으므로 인스턴스 필드 사용에 주의해야 합니다.
- HTML을 자바에서 직접 작성하면 관심사 분리가 안 되어 유지보수가 어려워집니다.
