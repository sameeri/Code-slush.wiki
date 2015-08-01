slush uses gulp to run tasks defined in the slushfile. A `slushfile` is actually a `gulpfile` with a new name. It contains some tasks. The default task is treated as the `generator`. Other tasks are treated as sub generators.

So the answer to the question is `Code`.

What would the code do?

Well, any scaffolding tool basically does the following:

* Ask user some questions
* Process the answers
* Have some project template files
* Substitute values into templates as necessary
* Write files to a predetermined directory structure
* Address file conflicts
* Install project dependencies

A slush generator is no different. It has the same ingredients.

> What questions to ask, and what to template out and where to write files to - is the essence of writing a slush generator.

gulp's `src`,`dest` methods play an important role in the creation of a slush generator. Since a slushfile is nothing but a JS file requiring gulp, gulp plugins can be used. To ask user questions, the Inquirer library can be used.

|To achieve|Use|
|----------|---|
|Asking Questions|Inquirer|
|Grabbing template files|gulp.src|
|Running Template files to generate actual files|gulp-template|
|Copying files to a directory|gulp.dest|
|Renaming files|gulp-rename|
|Resolving conflicts|gulp-conflict| 
|Installing project dependencies|gulp-install|

The `slush` docs have a [sample slushfile](https://github.com/slushjs/slush#sample-slushfile). This piece of code is actually what one need in most cases to do what a generator would do.

```js
var gulp = require('gulp'),
    install = require('gulp-install'),
    conflict = require('gulp-conflict'),
    template = require('gulp-template'),
    inquirer = require('inquirer');

gulp.task('default', function (done) {
  inquirer.prompt([
    {type: 'input', name: 'name', message: 'Give your app a name', default: gulp.args.join(' ')}, // Get app name from arguments by default
    {type: 'confirm', name: 'moveon', message: 'Continue?'}
  ],
  function (answers) {
    if (!answers.moveon) {
      return done();
    }
    gulp.src(__dirname + '/templates/app/**')  // Note use of __dirname to be relative to generator
      .pipe(template(answers))                 // Lodash template support
      .pipe(conflict('./'))                    // Confirms overwrites on file conflicts
      .pipe(gulp.dest('./'))                   // Without __dirname here = relative to cwd
      .pipe(install())                         // Run `bower install` and/or `npm install` if necessary
      .on('end', function () {
        done();                                // Finished!
      })
      .resume();
  });
});
```

Since, gulp is based on streams, a nice chain can be formed describing the pipeline.

`You fetch your template files` >> `Run it through the template plugin` >> `Resolve any conflicts` >> ``Write the files to a destination` >> `Install dependencies` >> `Notify that you are done`.

 


