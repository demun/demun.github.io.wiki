# time-grunt

그런트 작업의 경과된 시간을 표시합니다.

![time-grunt](https://raw.githubusercontent.com/sindresorhus/time-grunt/master/screenshot.png)


## 설치

```shell
npm install --save-dev time-grunt
```


## 사용법

```javascript
// Gruntfile.js 
module.exports = function (grunt) {
    // require it at the top and pass in the grunt instance 
    require('time-grunt')(grunt);
 
    grunt.initConfig();
}
```



### 선택적 콜밸

타이밍 통계를 수집할 경우, 콜백에 전달합니다.

If you want to collect the timing stats for your own use, pass in a callback:

```javascript
require('time-grunt')(grunt, function (stats, done) {
    // 원하는대로 통계를 가져온다
    uploadReport(stats);
 
    // 종료할때 그런트에 알려준다.
    done();
});
```



### 깨끗한 레이아웃

전체 시간의 1% 미만을 작업할때는 복잡해지지 않도록 숨겨집니다.

`grunt --verbose` 은 모든 작업을 볼 수 있습니다.



### License
MIT © [Sindre Sorhus](http://sindresorhus.com/)