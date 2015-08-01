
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

slush uses gulp to run tasks defined in the slushfile. A `slushfile` is actually a `gulpfile` with a new name. It contains some tasks. The default task is treated as the `generator`. Other tasks are treated as sub generators.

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
