# 3.html task

html 작업인 includes , htmllint 모듈의 사용예제 및 방법

`html task` 에서는 `includes` , `htmllint` 등의 플러그인을 통해서 `html` 을 만듭니다.






## includes

`includes` 는 `html` 내에 `html` 을 포함할 수 있습니다.

자주 사용하는 부분을 분리해서 `인클루드문` 을 통해 제작 및 유지보수하기 좋습니다.

`includes` 의 장점은 모든 `html` 파일의 부모 자식간의 들어쓰기가 그대로 유지 됩니다.

만약 `html` 에서 변수를 사용하여 문자 등을 변경하고 싶으면, [grunt-include-replace](https://www.npmjs.com/package/grunt-include-replace) , [grunt-contrib-handlebars](https://www.npmjs.com/package/grunt-contrib-handlebars) , [grunt-mustache-html](https://www.npmjs.com/package/grunt-mustache-html) 등을 사용하세요. 


`includes` 의 사용법, 예제, 옵션은 다음 주소를 참고하세요.






includes 예제

```
includes: {
    dist: {
        cwd: 'app/docs/html/',
        src: ['**/*.html'],
        dest: 'dist',
        options: {
            flatten: true,
            includePath: '<%= config.app %>/docs/include/'
        }
    }
},
```











## htmlhint


`htmlhint` 는 오류구문을 검사하는 플러그인 입니다.



htmlhint 예제

```
htmlhint: {
    options: {
        htmlhintrc: 'gruntConfig/.htmlhintrc'
    },
    dist: [
        '<%= config.app %>/docs/html/**/*.html',
        '<%= config.app %>/docs/inclode/**/*.html',
        '!<%= config.app %>/docs/html/test/sbi.html'
    ]
},
```



