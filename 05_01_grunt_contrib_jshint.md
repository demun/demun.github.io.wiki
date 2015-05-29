# grunt-contrib-jshint

[grunt-contrib-jshint 원문](https://github.com/gruntjs/grunt-contrib-jshint)

`JSHint` 로 파일을 검증합니다.

> 전문번역이 아니라 원문과 다소 다를수 있으며, 이해하는데 중점을 두시기 바랍니다.

***

## 시작하기


이 플러그인은 `grunt` ~0.4.0 버젼이 필요합니다.

[Grunt](http://gruntjs.com/) 의 [Grunt 시작하기](http://gruntjs.com/getting-started)를 확인해야합니다. 
이 문서는 [Gruntfile](http://gruntjs.com/sample-gruntfile)을 만들뿐만 아니라 설치하고 `Grunt` 플러그인을 사용합니다.

이 과정에 익숙하다면, 당신은 다음 명령으로 이 플러그인을 설치할 수 있습니다:

```
npm install grunt-contrib-jshint --save-dev
```

플러그인이 설치되면, Gruntfile 내에서 자바스크립트의 코드로 아래의 명령을 사용할 수 있습니다 :

```
grunt.loadNpmTasks('grunt-contrib-jshint');
```

***


## Jshint 작업

`grunt jshint` 명령으로 이 작업을 실행합니다.

Run this task with the grunt jshint command.


작업대상 파일 및 옵션은 [Grunt 작업 구성가이드](http://gruntjs.com/configuring-tasks)에 따라 지정될 수 있습니다.

Task targets, files and options may be specified according to the grunt Configuring tasks guide.



`JSHint` 의 오류에 대한 자세한 설명은 [jslinterrors.com](jslinterrors.com) 을 방문하십시요.

For more explanations of the lint errors JSHint will throw at you please visit jslinterrors.com.

*****



## Options

모든 옵션은 [jshint](http://jshint.com/) 에 전달되고, `jshint` 가 지원하는 옵션을 지정할 수 있습니다.

지원되는 옵션의 목록은 [JSHint 문서](http://jshint.com/docs/) 를 참고하십시요.

몇 가지 추가 옵션이 지원됩니다





### globals

Type: Object
Default: null

이름과 같은 키와 부울값을 할당 할 경우 그것이 전역 변수인지 확인합니다.

A map of global variables, with keys as names and a boolean value to determine if they are assignable. 

이것은 세번째 인수로 `JSHINT` 함수에 전달되지만, 표준 JSHint 옵션이 아닙니다.

This is not a standard JSHint option, but is passed into the JSHINT function as its third argument. 

자세한 내용은 [JSHint 설명서](http://jshint.com/docs/)를 참조하십시오.

See the JSHint documentation for more information.



### jshintrc

Type: String or true
Default: null

`true` 로 설정하면, `jshint` 로 전송되지 않고, 설정된 파일 기준으로 `.jshintrc` 파일을 검색합니다.

If set to true, no config will be sent to jshint and jshint will search for .jshintrc files relative to the files being linted.

파일 이름을 지정하면, 거거에 정의된 전역 옵션이 사용됩니다.

If a filename is specified, options and globals defined therein will be used. 

`jshintrc` 파일은 유효한 `json` 의 형태여야 합니다.

The jshintrc file must be valid JSON and looks something like this:

```javascript
{
	"curly": true,
	"eqnull": true,
	"eqeqeq": true,
	"undef": true,
	"globals": {
		"jQuery": true
	}
}
```

`jshintrc` 설정은 `Grunt` 옵션과 병합되지 않으니 주의하십시요.

Be aware that jshintrc settings are not merged with your Grunt options.



### extensions

Type: String
Default: ''

`non-dot-js` 확장의 목록을 검사합니다.

A list of non-dot-js extensions to check.



### ignores

Type: Array
Default: null

파일과 디렉토리 목록을 무시합니다. 설정 및 병합하지 않는 경우는 `.jshintignore` 파일을 대체합니다.

A list of files and dirs to ignore. This will override your .jshintignore file if set and does not merge.



### force

Type: Boolean
Default: false

`true` 로 설정하면 `jshint` 오류를 보고하지 않지만 작업은 실패합니다.

Set force to true to report JSHint errors but not fail the task.




### reporter

Type: String
Default: null

이 플러그인의 출력을 수정할 수 있습니다.

Allows you to modify this plugins output. 


기본적으로는 내장된 `Grunt reporter` 를 사용합니다.

By default it will use a built-in Grunt reporter. 

사용자 정의 리포터 또는 `jshint` 에 내장된 리포터 중 하나의 경로를 설정해야 합니다:  jslint or checkstyle.

Set the path to your own custom reporter or to one of the built-in JSHint reporters: jslint or checkstyle.

참조 : [자신의 JSHint 리포터를 작성](http://jshint.com/docs/reporters/)

See also: Writing your own JSHint reporter.


또한 외부 리포터를 사용할 수 있습니다.

You can also use an external reporter. 

예를들어 [jshint-stylish](https://github.com/sindresorhus/jshint-stylish) :

For example jshint-stylish:

```
$ npm install --save-dev jshint-stylish
```

```javascript
options: {
    reporter: require('jshint-stylish')
}
```



### reporterOutput

Type: String
Default: null

리포터 결과를 파일로 지정합니다. reporterOutput가 지정되면 모든 출력은 지정된 파일 경로에 기록하는 대신 표준 출력에 인쇄됩니다.

Specify a filepath to output the results of a reporter. If reporterOutput is specified then all output will be written to the given filepath instead of printed to stdout.





## 사용 예

### Wildcards

이 예에서, `grunt jshint` 실행하는 `all` 은 `jshint` 의 기본 옵션으로, 프로젝트의 `Gruntfile.js` 뿐만아니라 `lib` 에 있는 모든 자바스크립트 파일과 `test` 디렉토리와 그것의 서브디렉토리를 검사 한다.

```javascript
// 프로젝트 구성
grunt.initConfig({
  jshint: {
    all: ['Gruntfile.js', 'lib/**/*.js', 'test/**/*.js']
  }
});
```

### 선 검사 후 병합

이 예에서, `grunt jshint` 의 실행은 "beforeconcat" 의 파일들을 "afterconcat" 로 설정합니다.
이것은 `grunt-contrib-concat` 플러그인의 `concat` 작업으로 `dist/output.js` 가 만들어진 후에 검사되기 때문에 적합하지 않다.

이경우, 먼저 "beforeconcat" 파일들을 실행하고, `concat` 실행하고, 그런후에 "afterconcat" 파일들을 실행해야 합니다. 그러면 `grunt` 는 `jshint:beforeconcat` 작업하고 `jshint:afterconcat` 후에 합니다.

> 즉 `jshint` 플러그인을 먼저 실행하고, 그 후에 `concat` 플러그인을 실행하라는 이야기 인것 같습니다.

```javascript
// 프로젝트 구성.
grunt.initConfig({
	concat: {
		dist: {
			src: ['src/foo.js', 'src/bar.js'],
			dest: 'dist/output.js'
		}
	},
	jshint: {
		beforeconcat: ['src/foo.js', 'src/bar.js'],
		afterconcat: ['dist/output.js']
	}
});
```



### `jshint` 옵션 및 전역 설정

이 예에서 사용자정의 `jshint` 옵션을 지정합니다.

참고: `jshint:uses_defaults` 은 기본 옵션을 사용하고, `jshint:with_overrides` 는 해당 작업의 옵션으로 검사됩니다.

> `uses_defaults` 는 전역옵션을 사용하고, `with_overrides` 는 하위에 있는 지역옵션을 사용한다는 이야기 입니다.

```javascript
// 프로젝트 구성
grunt.initConfig({
	jshint: {
		options: {
			curly: true,
			eqeqeq: true,
			eqnull: true,
			browser: true,
			globals: {
				jQuery: true
			},
		},
		uses_defaults: ['dir1/**/*.js', 'dir2/**/*.js'],
		with_overrides: {
			options: {
				curly: false,
				undef: true,
			},
			files: {
				src: ['dir3/**/*.js', 'dir4/**/*.js']
			},
		}
	},
});
```



### 특정 경고를 무시

특정 경고를 무시하려는 경우 :

```
[L24:C9] W015: Expected '}' to have an indentation at 11 instead at 9.
```

> 역자: 이것은 경고문구 입니다. 들여쓰기 세로라인을 의미하는것 같습니다. 
> '}' 대신 9에서 11로 들여쓰기하라는 경고 문구를 무시할때를 말하는것 같습니다.


옵션으로 경고 `id` 에 `-` 를 추가 할 수 있습니다.


```javascript
grunt.initConfig({
	jshint: {
		ignore_warning: {
			options: {
				'-W015': true,
			},
			src: ['**/*.js'],
		},
	},
});
```

## [릴리즈내역](https://www.npmjs.com/package/grunt-contrib-jshint#release-history)
