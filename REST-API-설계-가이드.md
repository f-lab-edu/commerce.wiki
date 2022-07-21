## URL 규칙

### 계층관계를 나타낼 때는 /(slash) 구분자를 사용해야한다.

BAD:    `http://api.example.com/shapes_polygons_quadrilaterals_squares`

GOOD: `http://api.example.com/shapes/polygons/quadrilaterals/squares`

### 마지막에 `/`(slash) 포함하지 않는다.

BAD:    `http://api.example.com/firstProject/`

GOOD: `http://api.example.com/firstProject`

### 소문자를 사용한다.

BAD:    `http://api.example.com/FIRST-PROJECT`

GOOD: `http://api.example.com/first-project`

### _(underbar) 대신 -(dash)를 사용한다.

BAD:    `http://api.example.com/first_project`

GOOD: `http://api.example.com/first-project`

### URI에 작성되는 영어를 복수형으로 작성한다.

BAD:    `http://api.example.com/student`

GOOD: `http://api.example.com/students`

### CURD 행위는 URL에 포함하지 않는다.

BAD:    `http://api.example.com/students/post`

GOOD: `http://api.example.com/students`

### 파일 확장자는 URI에 포함시키지 않는다.

BAD:    `http://api.example.com/students/3248234/courses/2005/fall.json`

GOOD: `http://api.example.com/students/3248234/courses/2005/fall`

---

## Set HTTP Headers

### Content-Type은 json를 이용하자.

---

## Use HTTP status

### 의미에 맞는 HTTP status를 리턴한다

    BAD
    
    ```
    HTTP/1.1 200 OK
    {
        "result" : false,
        "status" : 400
    }
    ```
    
    GOOD
    
    ```
    HTTP/1.1 400 Bad Request
    {
        "msg" : "check your parameter"
    }
    ```
### HTTP status만으로 상태 에러를 나타낸다

    BAD
    
    ```
    HTTP/1.1 404 Not Found
    {
        "code" : 404,
        "error_code": -765
    }
    ```
    
    GOOD
    
    ```
    HTTP/1.1 404 Not Found
    {
        "code" : -765,
        "more_info" : "https://api.test.com/errors/-765"
    }
    ```
    

---

## Use the correct HTTP status code.

### 성공 응답은 `2XX`로 응답한다.
### 실패 응답은 `4XX`로 응답한다.

---
## 출처
* https://library.gabia.com/contents/tech/8339/
* https://dzone.com/articles/7-rules-for-rest-api-uri-design-1