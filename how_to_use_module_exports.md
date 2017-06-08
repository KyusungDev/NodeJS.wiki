## module.exports?
모듈화 작업을 위해 Node.js가 CommonJS API 표준을 사용하여 구현한 모듈화 선언 방식이다.

## module.exports와 exports의 차이점
모듈을 선언하고 사용할 때 두 가지를 혼용해서 사용하는데 둘 간의 차이점은 없다.  
아래 코드처럼 exports는 module.exports를 참조(call by reference)하기 때문에 결국 동일한 객체를 가리킨다.
다만, 최종적으로는 module.exports를 리턴하기 때문에 exports를 변경해도 module 객체에는 영향을 줄 수 없다.

```js
var module = { exports: {} };
var exports = module.exports;
return module.exports;
```

코드의 일관성 유지를 위해 한가지 방식을 사용하는것이 좋아보인다. 

## module.exports를 사용하는 방법
### 1) 함수 객체로 내보내기
가장 일반적인 방법으로 함수를 export 한다.  
require를 사용하여 module.exports에 정의된 함수를 로딩한다.  

```js
// make_sandwich.js
var fridge = require ('./fridge');
// var fridge = {
//                bread: function() { ... },
//                egg: 'egg: 1'
//              };

function makeSandwich() {
  return {sandwich: fridge.bread() + ' ' + fridge.egg};
}
console.log(makeSandwich());
// => { sandwich: 'bread: 2 egg: 1' }

```
```js
// fridge.js

exports.bread = function bread() {
  return 'bread: 2';
};

exports.egg = 'egg: 1';
// exports = {
//              bread: function bread() { ... },
//              egg: 'egg: 1'
//           };
```

### 2) module.exports를 사용하여 export 하기
``module.exports``를 사용하여 인터페이스를 직접 export 한다.

```js
// bread.js

module.exports = function() {
  return 'bread: 2';
};
```
```js
// make_sandwich.js

var bread = require ('./bread');

function makeSandwich() {
  return {sandwich: bread() + ' with some eggs'};
}

console.log(makeSandwich());
// => { sandwich: 'bread: 2 with some eggs' }
```


참조 : [JavaScript 표준을 위한 움직임: CommonJS와 AMD](http://d2.naver.com/helloworld/12864)  
참조 : [RequireJS - AMD의 이해와 개발](http://d2.naver.com/helloworld/591319)  
참조 : [module.exports와 exports의 차이점](http://programmingsummaries.tistory.com/340)  
참조 : [The Node.js Way - How `require()` Actually Works](http://fredkschott.com/post/2014/06/require-and-the-module-system/)  
참조 : [[Node.js] Art of Node 정리](http://mobicon.tistory.com/304)  
참조 : [Javascript - 모듈 export/import](http://hochulshin.com/javascript-module-export-import/)  