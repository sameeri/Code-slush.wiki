Let's create a slush generator!

When you run slush <generator-name>:

``` 
slush <generator-name>
```

We know how slush tries to find generators. 

* It looks at the global node modules path. 
* Also it looks for local paths.
* It looks for folders named with "slush-"

And for execution:

* Tries to find gulp installed in the generator's node modules.
* Expects a slushfile in the generator's directory.
* Expects the `default` task to be present in the slushfile.
* Invokes gulp using liftoff by passing the slushfile as an argument.

That's all we need to know to get started with a slush-generator.

So to create a slush generator, 

* Name the folder your generator resides in slush-<generatorname>.
* Install gulp as a dependency.
* Have a slushfile.js
* Require gulp in the slushfile and have atleast one gulp task in the slushfile. This task should be named default.

> slush just runs gulp. slushfile is just a file with gulp tasks. The default task is the generator task.


```sh
$ mkdir slush-basic-generator && cd slush-basic-generator
```

```js
$ npm init
```

Answer those questions. Make sure to have `slushgenerator` as one of the keywords.

Next create a sushfile.js.

```js
var gulp = require('gulp');

gulp.task('default', function(){
  console.log('A basic slush generator..');
});
```

