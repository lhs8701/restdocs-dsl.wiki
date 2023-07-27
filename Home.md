## 🎯 기본

### ApiDocumentUtils

```java
public interface ApiDocumentUtils {

    static OperationRequestPreprocessor documentRequest() {
        return preprocessRequest(
                modifyUris()
                        .scheme("http")
                        .host("localhost")
                        .port(8080),
                prettyPrint());
    }

    static OperationResponsePreprocessor documentResponse() {
        return preprocessResponse(
                modifyHeaders().remove("Vary"),
                modifyHeaders().remove("X-Content-Type-Options"),
                modifyHeaders().remove("X-XSS-Protection"),
                modifyHeaders().remove("Cache-Control"),
                modifyHeaders().remove("Pragma"),
                modifyHeaders().remove("Expires"),
                modifyHeaders().remove("X-Frame-Options"),
                prettyPrint());
    }
}
```

스니펫 생성 시, 기타 설정을 하기 위한 인터페이스이다. 

- Body에 표시되는 Json 데이터를 보기 좋게 표시한다.
- Http Response에 표기되는 불필요한 헤더 정보를 지운다.
    - Vary
    - X-Content-Type-Options
    - Cache-Control
    - Pragma
    - Expires
    - X-Frame-Options

### Docable

```java
public interface Docable {
    Snippet toSnippets();
}
```

- Docs 설정을 할 수 있음을 나타내는 인터페이스
- 다음 8개의 객체가 Docable을 구현한다.
    - `RestDocsHeader` Request Header를 표기하는 Docable
    - `RestDocsPathParam` : Path Parameter를 표기하는 Docable
    - `RestDocsQueryParam` : Query Parameter를 표기하는 Docable
    - `RestDocsRequest` : Request Fields를 표기하는 Docable
    - `RestDocsResponse` : Response Fields를 표기하는 Docable
    - `RestDocsRequestPart` : Request Part를 표기하는 Docable
    - `RestDocsRequestPartField` : Request Part Field를 표기하는 Docable
- `toSnippets()` : `org.springframework.restdocs.snippet.Snippet` 을 리턴하는 메서드

### RestDocsAdapter

```java
public class RestDocsAdapter {
    public static RestDocumentationResultHandler docs(String name, Docable... docables) {
        return document(name,
                documentRequest(),
                documentResponse(),
                castToSnippet(docables)
        );
    }

    static Snippet[] castToSnippet(Docable... docables) {
        Snippet[] snippets = new Snippet[docables.length];

        for (int i = 0; i < docables.length; i++) {
            Docable elem = docables[i];
            if (elem instanceof RestDocsHeader) {
                Snippet snippet = ((RestDocsHeader) elem).toSnippets();
                snippets[i] = snippet;
            }
            else if (elem instanceof RestDocsPathParam) {
                Snippet snippet = ((RestDocsPathParam) elem).toSnippets();
                snippets[i] = snippet;
            }
            else if (elem instanceof RestDocsQueryParam) {
                Snippet snippet = ((RestDocsQueryParam) elem).toSnippets();
                snippets[i] = snippet;
            }
            else if (elem instanceof RestDocsRequest) {
                Snippet snippet = ((RestDocsRequest) elem).toSnippets();
                snippets[i] = snippet;
            }
            else if (elem instanceof RestDocsResponse) {
                Snippet snippet = ((RestDocsResponse) elem).toSnippets();
                snippets[i] = snippet;
            }
            else if (elem instanceof RestDocsRequestPart) {
                Snippet snippet = ((RestDocsRequestPart) elem).toSnippets();
                snippets[i] = snippet;
            }
            else if (elem instanceof RestDocsRequestPartField) {
                Snippet snippet = ((RestDocsRequestPartField) elem).toSnippets();
                snippets[i] = snippet;
            }
            else{
                throw new RuntimeException("잘못된 DSL 문법입니다.");
            }
        }

        return snippets;
    }
}
```

- `docs()`
    - RestDocs 코드의 시작 부분이다.
    - 첫번째 파라미터에는 생성할 스니펫 파일의 이름을 전달한다.
    - 두번째 파라미터부터는 문서에 포함할 스니펫을 전달한다. 다음과 같은 Docable 타입이 올 수 있다.
        - `RestDocsHeader` Request Header를 표기하는 Docable
        - `RestDocsPathParam` : Path Parameter를 표기하는 Docable
        - `RestDocsQueryParam` : Query Parameter를 표기하는 Docable
        - `RestDocsRequest` : Request Fields를 표기하는 Docable
        - `RestDocsResponse` : Response Fields를 표기하는 Docable
        - `RestDocsRequestPart` : Request Part를 표기하는 Docable
        - `RestDocsRequestPartField` : Request Part Field를 표기하는 Docable

## 🎯 Header

### HeaderElement

```java
public class HeaderElement {
    private final String name;
    private String description;
    private Boolean optional;

    public HeaderElement(String name) {
        this.name = name;
    }

    public static HeaderElement header(String name){
        return new HeaderElement(name);
    }

    public HeaderElement description(String description) {
        this.description = description;
        return this;
    }

    public HeaderElement optional() {
        this.optional = true;
        return this;
    }

    public String getName() {
        return name;
    }

    public String getDescription() {
        return description;
    }

    public Boolean isOptional() {
        return optional;
    }
}
```

- `HeaderElement`는 3개의 속성을 가질 수 있다.
    - `name`: 헤더 이름
    - `description` : 헤더 설명
    - `optional` : optional 여부
- `RestDocsHeader` 에 사용된다.

### RestDocsHeader

```java

public class RestDocsHeader implements Docable {

    private final HeaderElement[] headerElements;

    public RestDocsHeader(HeaderElement[] headerElements) {
        this.headerElements = headerElements;
    }

    public static RestDocsHeader requestHeaders(HeaderElement... headerElements) {
        return new RestDocsHeader(headerElements);
    }

    public RequestHeadersSnippet toSnippets() {
        List<HeaderDescriptor> headerDescriptors = new ArrayList<>();
        for (HeaderElement member : headerElements) {
            HeaderDescriptor headerDescriptor = headerWithName(member.getName());
            if (member.getDescription() != null) {
                headerDescriptor.description(member.getDescription());
            }
            if (member.isOptional() != null) {
                headerDescriptor.optional();
            }
            headerDescriptors.add(headerDescriptor);
        }
        return HeaderDocumentation.requestHeaders(headerDescriptors);
    }
}
```

- API의 헤더를 설명하는 `Docable`의 구현체이다.
- `RestDocsHeader`는 `HeaderElement` 배열을 멤버 변수로 가진다.
- `toSnippets()` : RestDocs 라이브러리의 `HeaderDocumentation.requestHeaders()` 로 `RequestHeadersSnippet`을 생성한다.

### 예시

```java
import static hansol.restdocsdsl.docs.RestDocsAdapter.docs;
import static hansol.restdocsdsl.docs.RestDocsHeader.requestHeaders;
import static hansol.restdocsdsl.element.HeaderElement.header;

 @Test
 @DisplayName("Header")
 void test1() throws Exception {
     // given

     // when
     ResultActions actions = mvc.perform(post("/api/header")
             .header("test-header", "value"));

     // then
     actions.andExpect(status().isOk())
             .andDo(docs("header",
                     requestHeaders(
                             header("test-header").description("헤더")
                     )));
 }
```

> static import를 사용해 코드를 간소화하였다.
> 
- 문서
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/adc61dba-3dd9-4f60-8cc5-15110d93f287/Untitled.png)
    

## 🎯 Path Parameter

### ParamElement

```java
public class ParamElement {
    private final String name;
    private String description;
    private Boolean optional;

    public ParamElement(String name) {
        this.name = name;
    }

    public static ParamElement param(String name){
        return new ParamElement(name);
    }

    public ParamElement description(String description) {
        this.description = description;
        return this;
    }

    public ParamElement optional() {
        this.optional = Boolean.TRUE;
        return this;
    }

    public String getName() {
        return name;
    }

    public String getDescription() {
        return description;
    }

    public Boolean getOptional() {
        return optional;
    }
}
```

- `ParamElement`는 3개의 속성을 가질 수 있다.
    - `name`: 파라미터 이름
    - `description` : 파라미터 설명
    - `optional` : optional 여부
- `RestDocsPathParam`과 `RestDocsQueryParam`에 사용된다.

### RestDocsPathParam

```java

public class RestDocsPathParam implements Docable {
    private final ParamElement[] paramElements;

    public static RestDocsPathParam pathParams(ParamElement... paramElements) {
        return new RestDocsPathParam(paramElements);
    }

    public RestDocsPathParam(ParamElement[] paramElements) {
        this.paramElements = paramElements;
    }

    public PathParametersSnippet toSnippets() {
        List<ParameterDescriptor> parameterDescriptors = new ArrayList<>();
        for (ParamElement member : paramElements) {
            ParameterDescriptor parameterDescriptor = parameterWithName(member.getName());
            if (member.getOptional() != null){
                parameterDescriptor.optional();
            }
            if (member.getDescription() != null){
                parameterDescriptor.description(member.getDescription());
            }
            parameterDescriptors.add(parameterDescriptor);
        }
        return RequestDocumentation.pathParameters(parameterDescriptors);
    }
}
```

- API의 Path Parameter를 설명하는 `Docable`의 구현체이다.
- `RestDocsPathParam` 은 `ParamElement`배열을 멤버 변수로 가진다.
- `toSnippets()` : RestDocs 라이브러리의 `RequestDocumentation.pathParameters()` 로 `PathParametersSnippet`을 생성한다.

### 예시

```java
import static hansol.restdocsdsl.docs.RestDocsAdapter.docs;
import static hansol.restdocsdsl.docs.RestDocsPathParam.pathParams;
import static hansol.restdocsdsl.element.ParamElement.param;

@Test
 @DisplayName("Path Parameter")
 void test4() throws Exception {
     // given

     // when
     ResultActions actions = mvc.perform(post("/api/path-parameter/{id}", "abc"));

     // then
     actions.andExpect(status().isOk())
             .andDo(docs("path-parameter",
                     pathParams(
                             param("id").description("아이디")
                     )));
 }
```

> static import를 사용해 코드를 간소화하였다.
> 
- 문서
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6c95be5d-ef09-4f0b-9456-da3287e47fac/Untitled.png)
    

## 🎯 Query Parameter

### ParamElement

```java
public class ParamElement {
    private final String name;
    private String description;
    private Boolean optional;

    public ParamElement(String name) {
        this.name = name;
    }

    public static ParamElement param(String name){
        return new ParamElement(name);
    }

    public ParamElement description(String description) {
        this.description = description;
        return this;
    }

    public ParamElement optional() {
        this.optional = Boolean.TRUE;
        return this;
    }

    public String getName() {
        return name;
    }

    public String getDescription() {
        return description;
    }

    public Boolean getOptional() {
        return optional;
    }
}
```

- `ParamElement`는 3개의 속성을 가질 수 있다.
    - `name`: 파라미터 이름
    - `description` : 파라미터 설명
    - `optional` : optional 여부
- `RestDocsPathParam`과 `RestDocsQueryParam`에 사용된다.

### RestDocsQueryParam

```java
public class RestDocsQueryParam implements Docable {
    private final ParamElement[] paramElements;

    public RestDocsQueryParam(ParamElement[] paramElements) {
        this.paramElements = paramElements;
    }

    public static RestDocsQueryParam queryParams(ParamElement... paramElements) {
        return new RestDocsQueryParam(paramElements);
    }

    public QueryParametersSnippet toSnippets() {
        List<ParameterDescriptor> parameterDescriptors = new ArrayList<>();
        for (ParamElement member : paramElements) {
            ParameterDescriptor parameterDescriptor = parameterWithName(member.getName());
            if (member.getOptional() != null){
                parameterDescriptor.optional();
            }
            if (member.getDescription() != null){
                parameterDescriptor.description(member.getDescription());
            }
            parameterDescriptors.add(parameterDescriptor);
        }
        return RequestDocumentation.queryParameters(parameterDescriptors);
    }
}
```

- API의 Path Parameter를 설명하는 `Docable`의 구현체이다.
- `RestDocsQueryParam`은 `ParamElement`배열을 멤버 변수로 가진다.
- `toSnippets()` : RestDocs 라이브러리의 `RequestDocumentation.queryParameters()` 로 `QueryParametersSnippet`을 생성한다.

### 예시

```java
import static hansol.restdocsdsl.docs.RestDocsAdapter.docs;
import static hansol.restdocsdsl.docs.RestDocsQueryParam.queryParams;
import static hansol.restdocsdsl.element.ParamElement.param;

 @Test
 @DisplayName("Query Parameter")
 void test5() throws Exception {
     // given

     // when
     ResultActions actions = mvc.perform(post("/api/query-parameter")
             .queryParam("age", "25"));

     // then
     actions.andExpect(status().isOk())
             .andDo(docs("query-parameter",
                     queryParams(
                             param("age").description("나이")
                     )));
 }
```

> static import를 사용해 코드를 간소화하였다.
> 
- 문서
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6236a6cc-d4a0-4c6e-89f7-0978429e600b/Untitled.png)