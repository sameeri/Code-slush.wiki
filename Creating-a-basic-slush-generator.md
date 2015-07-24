Let's go ahead create a slush generator!

When you run slush:

```sh 
slush <generator-name>
```

We know how slush tries to find generators. 

* It looks at the global node modules path for folders named with "slush-"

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

Awesome! Now just `npm link` it to make it available in the global modules.

```sh
$ npm link
c:\Program Files\nodejs\node_modules\slush-basic-generator -> c:\work2\slush-basic-generator

$ slush
[slush] Installed generators
[slush] ├── angular (0.4.5)
[slush] ├── basic-generator (1.0.0)
[slush] ├── generator (0.2.7)
[slush] ├── hapi (1.0.0)
[slush] └── node (0.2.1)
```

It found the generator installed.  Great! Now run it.

```sh
$ slush basic-generator
[slush] Using slushfile c:\Program Files\nodejs\node_modules\slush-basic-generator\slushfile.js
[16:32:04] Starting 'basic-generator:default'...
A basic slush generator..
[16:32:04] Finished 'basic-generator:default' after 94 μs
[slush] Scaffolding done
```

Our generator is found and executed. It does nothing much. Just console logs a message. 

But that IS a slush generator!!

#### What actually goes into a slush generator?

Any scaffolding tool basically does the following:

* Ask user some questions
* Process the answers
* Have some project template files
* Substitute values into templates as necessary
* Write files to a predetermined directory structure
* Address file conflicts

A slush generator is no different. It has the same ingredients.

> What questions to ask, and what to template out and where to write files to - is the essence of writing a slush generator.

#### Using the "generator" generator 


