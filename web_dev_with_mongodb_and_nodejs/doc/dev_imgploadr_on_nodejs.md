## 디자인
- http://imgur.com 사이트 복사판 구현
- 방문자가 사이트에 이미지를 업로드하고 최신 순서로 정렬된 이미지를 탐색할 수 있게한다.
- 업로드된 이미지는 제목과 상세 설명, 확대된 이미지를 보여주는 상세 페이지를 갖는다.
- 방문자는 이미지에 '좋아요'를 하거나 댓글을 남길 수 있다.
- 공통 사이드바는 리스팅 페이지와 상세 페이지에서 보이며, 가장 유명한 이미지와 최신 댓글 같은 일반적인 자료를 노출한다.

## 파일 구조
```
/imgPloadr
├──/helper
|  ├── comments.js
|  ├── images.js
|  ├── sidebar.js
|  └── stats.js
├──/contorllers
|  ├── home.js
|  └── image.js
├──/models
|  ├── comment.js
|  ├── image.js
|  └── index.js
├──/views
|  ├──/layouts
|  |   └── main.handlebars
|  ├──/partials
|  |   ├── comments.handlebars
|  |   ├── popular.handlebars
|  |   └── stat.handlebars
|  ├── image.handlebars
|  └── index.handlebars
├──/public
|  ├──/js
|  |   └── scripts.js
|  └──/upload
├──/server
|  ├──/public
|  ├──/upload
|  ├── configure.js
|  └── routes.js
├── package.json
└── server.js
```

## 구현
- 웹 사이트의 화면은 반응형 대응을 위해 부트스트랩을 사용한다.  
- 서버는 express 미들웨어를 사용하여 요청을 처리하고 라우터를 사용해 MVC구조를 만든다.  
- 뷰는 핸들바를 사용해 템플릿을 만들고 컨트롤러를 통해 렌더링하는 형태로 구현한다.  

**사용 미들웨어**
- morgan
- body-parser
- method-override
- cookieParser
- errorhandler
- Handlerbars

참조 : [Node.js express 모듈](http://blog.movenext.co.kr/87)

**사용 모듈**
- moment
- multer
- MD5
- fs
- path
- mongoose
- async
- foreverjs : Node 앱을 데몬으로 구동하기 위해서 사용함.

## DB
DB는 MongoDB를 사용하며 mongoose를 사용해 스키마를 정의하고 모델을 만들어 데이터를 저장한다.

## 결과
![](https://github.com/KyusungDev/NodeJS/wiki/web_dev_with_mongodb_and_nodejs/images/dev_imgploadr_on_nodejs_1.png)