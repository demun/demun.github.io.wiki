# grunt-sass

[grunt-sass 원문](https://github.com/sindresorhus/grunt-sass)

node-sass 를 사용하여 `sass` 파일 `css` 로 컴파일하기

이 작업은 C++ 로 제작된 [libsass](http://sass-lang.com/libsass) 컴파일러입니다. 기존의 루비 컴파일러보다 빠릅니다.


## Install

```sh
npm install grunt-sass --save-dev  
```

## 사용법

```sh
grunt.initConfig({
	// sass task
    sass: {
        options: {
            sourceMap: true
        },
        dist: {
            files: {
                'main.css': 'main.scss'
            }
        }
    }
});
 
```

포함은 하고 컴파일하고 싶지않은 파일은 파일이름에 밑줄(_)를 사용합니다. [Sass partial behaviour](http://sass-lang.com/documentation/file.SASS_REFERENCE.html#partials)


***



## Options


[node-sass](https://github.com/sass/node-sass#options) 옵션을 지원합니다.



***

- 이전글 [04_00_css_task](https://github.com/demun/demun.github.com/wiki/04_00_css_task)
- 다음글 [04_02_grunt_contrib_csslint](https://github.com/demun/demun.github.com/wiki/04_02_grunt_contrib_csslint)

