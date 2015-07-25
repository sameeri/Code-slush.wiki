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

But that IS a "working" slush generator!! It doesn't generate anything per se.

#### What actually goes into a slush generator?

Any scaffolding tool basically does the following:

* Ask user some questions
* Process the answers
* Have some project template files
* Substitute values into templates as necessary
* Write files to a predetermined directory structure
* Address file conflicts
* Install project dependencies

A slush generator is no different. It has the same ingredients.

> What questions to ask, and what to template out and where to write files to - is the essence of writing a slush generator.

slush uses gulp to run tasks defined in the slushfile. So gulp's `src`,`dest` methods play an important role in the creation of a slush generator. Since a slushfile is nothing but a JS file requiring gulp, gulp plugins can be used. To ask user questions, the Inquirer library can be used.

|To achieve|Use|
|----------|---|
|Asking Questions|Inquirer|
|Grabbing template files|gulp.src|
|Running Template files to generate actual files|gulp-template|
|Copying files to a directory|gulp.dest|
|Renaming files|gulp-rename|
|Resolving conflicts|gulp-conflict| 
|Installing project dependencies|gulp-install|

#### Templating

If you have ever used lodash/underscore, these libraries have a special string templating method [template](https://lodash.com/docs#template). The template method is highly sophisticated.

```js
var templateString = 'Hello <%= name %>';
var compiled = _.template(templateString);

var greeting = compiled({name: 'Sameeri Marryboyina'});
```

Here, we create a template string with special placeholders. `<%= property%>`. This is called a "interpolate" delimiter in lodash. The _.template method return a compiled function. We can pass an object with property name, and the compiled function will build a string for us. "Hello Sameeri Marryboyina" would be the value of greeting.

Most files are text files. They are huge string blocks. This idea of string interpolation can be applied to files that contain plain text. Files that have such placeholders are called template files. Template files are placeholder files. They contain special text that will be filled in with actual text. Project files, Project directory structure, code files can be templated out. Essentially, the idea of having project templates, and template files is to identify "repeated usage" and automate to generate the actual files, so you do not have to repeat yourself. 

Template Files are usually stored in a `templates` folder in a slush generator. This is not a requirement, just a common pattern. 

Let us go ahead and make our basic generator do something. Write out a README.md file based on a template.

Our template file is going to be really simple. 

In the templates folder, we shall create a `README.md` file that has the following.

```markdown
<%= projectName%>
==========
```

We shall follow the [sample slush file](https://github.com/slushjs/slush#sample-slushfile) and write out our slush file.

```js
var gulp = require('gulp'),
    install = require('gulp-install'),
    conflict = require('gulp-conflict'),
    template = require('gulp-template'),
    inquirer = require('inquirer');

gulp.task('default', function (done) {
  inquirer.prompt([
    {type: 'input', name: 'projectName', message: 'What is the project name? ', default: 'Project Awesome'},
    {type: 'confirm', name: 'moveon', message: 'Continue?'}
  ],
  function (answers) {
    if (!answers.moveon) {
      return done();
    }
    gulp.src(__dirname + '/templates/**')  
      .pipe(template(answers))                 
      .pipe(conflict('./'))                    
      .pipe(gulp.dest('./'))                   
      .pipe(install())                         
      .on('end', function () {
        done();                                
      })
      .resume();
  });
});
```


Using inquirer, we ask questions. Inquirer constructs an `answers` object that we pass to gulp-template plugin. Since we have the projectName property associated with the template file, the plugin can write out our project name.

Here, we do not even need to use gulp-install, but is included for a complete example.

If we install our dependencies and run our slush generator yet again,

```sh
$ npm install gulp-install gulp-conflict gulp-template inquirer --save-dev

$ slush basic-generator
[slush] Using slushfile c:\Program Files\nodejs\node_modules\slush-basic-generat
or\slushfile.js
[12:16:22] Starting 'basic-generator:default'...
? What is the project name?  Gladiator
? Continue? Yes
[12:16:28] [conflict] Creating README.md
[12:16:28] Finished 'basic-generator:default' after 5.26 s
[slush] Scaffolding done

$ ls
README.md

```

Gladiator should be written out to the README.md file! Awesomeness.

#### Resources

gulp's streaming philosophy and inquirer are just the components that we should be aware of in writing a slush generator! Couple of my resources are included here if you want to know more about them.

* [Inquirer](https://github.com/sameeri/Code-Inquirer/wiki)
* [Gulp](https://github.com/sameeri/Code-gulp/wiki)