# grunt-newer

[grunt-newer 원문](https://github.com/tschaub/grunt-newer)

> 작업중


Grunt 태스크를 가동시키려면 성공적으로 실행된 최종 파일 이후 수정된 소스파일들과 같이 실행하라 

새로운 newer파일들 하고만 함께 실행되도록 Grunt 태스크를 설정하라

시놉시스: newer 태스크가 또다른 태스크를 src파일(a, b)들과 함께 실행하기 위해 환경설정을 할것이다.
dest 파일보다 새로운 
최종 성공적으로 실행된 파일보다 새로운(dest파일이 없을 경우..)


## Getting Started

- 시작하기


이플러그인은 Grunt~0.4.1을 필요로 한다.
만일 이전에 Grunt를 사용한 경험이 없다면 gruntfile.js를 어떻게 생성하는가와 설치방법, 플러그인의 사용법등을 설명하고 있는 그런트 시작하기 가이드를 꼭 읽어보기 바란다.

그 내용을 숙지했다면 아래의 명령어로 이 플러그인을 설치할 수 있을것이다.

```shell
npm install grunt-newer --save-dev
```

그리고 플러그인이 설치되면 아래 자바스크립트 문구와 같이 gruntfile.js에 나타날 것이다.

```shell
grunt.loadNpmTasks('grunt-newer');
```



## The newer task

newer태스크는 어떤 특별한 설정도 필요로 하지 않는다. 사용하기 위해서는 다른 태스크가 실행될때 단지 newer를첫번째 인수로 추가하면 된다. 

예를 들어 이전 몇몇 파일들이 축소된 최종 파일보다 새로울때 소스를 축소하기 위하여 uglify를 사용하고자 한다면 uglify태스크를 환경설정하라, 그리고 맨앞에 새롭게 태스크를 등록하라.

```javascript
grunt.initConfig({
  uglify: {
    all: {
      files: {

        'dest/app.min.js': ['src/**/*.js']
      }
    }
  }
});

grunt.loadNpmTasks('grunt-contrib-uglify');
grunt.loadNpmTasks('grunt-newer');

grunt.registerTask('minify', ['newer:uglify:all']);
```


위의 설정으로 만일 하나 이상의 src/**/*.js파일들이 dest/app.min.js파일보다 새롭다면 축소된 태스크가 uglify를 실행시킬것이다.

위의 예에서  newer태스크가 어떻게 src와 dest파일을 규정하는 다른 태스크들과 함께 작업하는지 볼 수 있다. 이 케이스에서 보면 어떤 src파일들이 포함되어 있는지 알기 위해서 src파일들의 수정 시간과 상대적인 dest파일들의 수정시간과 비교된다.

newer태스크 또한 어떠한 dest파일도 생성하지 않는 태스크와 함께 사용될 수 있다.
이 케이스에서 newer는 같은 태스크의 최종 성공적으로 실행된 파일보다 새로운 파일들만을 사용하려한다.

예를 들어 최종적으로 성공적으로 실행된 이후 수정된 파일들에서만 JSHint를 실행하고자 한다면 jshint 태스크를 환경설정하라, 그리고 앞단에 새롭게 태스크를 등록하라.

```javascript
grunt.initConfig({
  jshint: {
    all: {
      src: 'src/**/*.js'
    }
  }
});

grunt.loadNpmTasks('grunt-contrib-jshint');
grunt.loadNpmTasks('grunt-newer');

grunt.registerTask('lint', ['newer:jshint:all']);
```

위의 설정과 함께 실행된 grunt lint 가 jshint(같은 태스크의 최종 성공적실행 이후 수정된 jshint.all.src config안의 파일들만을 사용하기 위한 모든 태스크들)를 설정할것이다. 

처음 jshint:newer(모든 태스크가 실행된다) 모든 소스 파일들이 사용되어진다. 그이후 수정한  그 파일들만이 linter를 통해 실행될것이다.

또다른 예는 watch접속사안의 newer태스크를 사용하기 위한 예이다. 예를 들어 하나라도 수정이 된 .js파일들에 linter를 실행하기 위해서는 watch를 셋업해야 할것이다.

newer태스크에서 모든 파일에 linter를 재실행 하는 대신에 변경된 파일에만 실행될 필요가 있다. 

```javascript
var srcFiles = 'src/**/*.js';

grunt.initConfig({
  jshint: {
    all: {
      src: srcFiles
    }
  },
  watch: {
    all: {
      files: srcFiles,
      tasks: ['newer:jshint:all']
    }
  }
});

grunt.loadNpmTasks('grunt-contrib-jshint');
grunt.loadNpmTasks('grunt-contrib-watch');
grunt.loadNpmTasks('grunt-newer');
``` 

위의 설정과 같이 실행중인 grunt jshint watch 가  jshint 와 함께 모든 파일을 첫번째 lint 할것이다. 그리고 watch를 셋업할 것이다. 소스파일에 어떤 변화라도 생기면 jshint태스크가 수정된 파일에만 실행되어질것이다.

노트: 만일 dest파일들과 함께 태스크가 설정되어지면 newer가 해당하는 dest파일보다 새로운 파일에만 실행되어질 것이다.


## Options for the newer task

In most cases, you shouldn't need to add any special configuration for the newer task. Just grunt.loadNpmTasks('grunt-newer') and you can use newer as a prefix to your other tasks. The options below are available for advanced usage.


### options.cache

type: `string`
default: `node_modules/grunt-newer/.cache`

To keep track of timestamps for successful runs, the newer task writes to a cache directory. The default is to use a .cache directory within the grunt-newer installation directory. If you need timestamp info to be written to a different location, configure the task with a cache option.
Example use of the cache option:

```javascript
grunt.initConfig({
  newer: {
    options: {
      cache: 'path/to/custom/cache/directory'
    }
  }
});
```

### options.override

type: `function(Object, function(boolean))`
default: `null`

The newer task determines which files to include for a specific task based on file modification time. There are occassions where you may want to include a file even if it has not been modified. For example, if a LESS file imports some other files, you will want to include it if any of the imports have been modified. To support this, you can provide an override function that takes two arguments:

- details - `Object`
    - task - `string` The currently running task name.
    - target - `string` The currently running target name.
    - path - `string` The path to a src file that appears to be "older" (not modified since the time below).
    - time - Date The comparison time. For tasks with dest files, this is the modification time of the dest file. For tasks without dest files, this is the last successful run time of the same task.
- include - `function(boolean)` A callback that determines whether this src file should be included. Call with true to include or false to exclude the file.

Example use of the override option:

```javascript
  grunt.initConfig({
    newer: {
      options: {
        override: function(detail, include) {
          if (detail.task === 'less') {
            checkForModifiedImports(detail.path, detail.time, include);
          } else {
            include(false);
          }
        }
      }
    }
  });
```

## That's it

Please [submit an issue](https://github.com/tschaub/grunt-newer/issues) if you encounter any trouble. Contributions or suggestions for improvements welcome!


## Known limitations

The newer task relies on Grunt's convention for specifying [src/dest mappings](http://gruntjs.com/configuring-tasks#files). So it should be expected to work with two types of tasks:

1) Tasks that specify both src and dest files. In this case, the task prefixed by newer will be configured to run with src files that are newer than the corresponding dest file (based on the mtime of files).

2) Tasks that specify only src files. In this case, the task prefixed by newer will be configured to run with src files that are newer than the previous successful run of the same task.

The newer task will not work as a prefix for the following tasks:

- [grunt-rsync](http://npmjs.org/package/grunt-rsync) - Though this task specifies src and dest files, the dest file is not generated based on src files (instead it is a directory).




***

- 이전글 [08_00_최적화](https://github.com/demun/demun.github.com/wiki/08_00_최적화)
- 다음글 [08_02_grunt_concurrent](https://github.com/demun/demun.github.com/wiki/08_02_grunt_concurrent)

