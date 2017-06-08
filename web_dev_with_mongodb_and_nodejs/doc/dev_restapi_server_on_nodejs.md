## REST API 서버 구현
Node.js를 이용해 간단한 Rest API 서버를 구현한다.

## 파일 구조
```
/rest
├── movies.json
├── package.json
└── server.js
```

## 구현
- 표준 HTTP 메소드 GET, POST, PUT, DELETE를 구현한다.
- request 모듈을 사용해 서드파티 API를 사용하는 방법을 구현한다.

**express 모듈**
- body-parser

**기타 모듈**
- express
- underscore

## 결과
JSONView 크롬 확장프로그램을 사용하여 서버에 접속해서 JSON 데이터를 출력한다.
![](https://github.com/KyusungDev/NodeJS/wiki/web_dev_with_mongodb_and_nodejs/images/dev_restapi_server_on_nodejs_1.png)

## 엔드포인트(RESTFul API URL) 사용(소비) 방법
- GET: http://localhost:3500/
- GET: http://localhost:3500/external-api (외부 API 사용)
- GET: http://localhost:3500/imdb (외부 API 사용)

**PUT/DELETE는 POSTMAN(크롬 확장 프로그램)을 이용해서 HTTP 메소드를 변경해야 한다**  
- PUT : http://localhost:3500/:id (:id = 숫자)
- DELETE : http://localhost:3500/:id (:id = 숫자)