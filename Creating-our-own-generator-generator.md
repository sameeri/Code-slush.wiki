When i use the slush-generator generator, it writes some files and installs a bunch of node modules.

Firstly, i want to inspect what kind of structure this `generator` generator has spit out and also i would like to go and read the [slush-generator code](https://github.com/chrisenytc/slush-generator) and understand how [this author](https://github.com/chrisenytc) thinks about a generator setup, learn from it.


```sh
sameeri@SMARRYBOYINA /c/sameeri/slush-node-module
$ ls
CHANGELOG        LICENSE    node_modules  slushfile.js
CONTRIBUTING.md  README.md  package.json  templates

$ cd templates
$ ls
```

I take a second to look at the various files generated. There are essentially project files, a templates directory with nothing in it, and the slushfile.

###### Code files

|Code file|template in source|
|---------|------------------|
|slushfile.js|https://github.com/chrisenytc/slush-generator/blob/master/templates/slushfile.js|

###### Project files

|Project file|template in source|
|------------|------------------|
|package.json|https://github.com/chrisenytc/slush-generator/blob/master/templates/package.json|
|travis.yml|https://github.com/chrisenytc/slush-generator/blob/master/templates/_travis.yml|

|Project file|template in source|
|------------|------------------|
|BSD License|https://github.com/chrisenytc/slush-generator/blob/master/templates/LICENSE_BSD|
|MIT License|https://github.com/chrisenytc/slush-generator/blob/master/templates/LICENSE_MIT|

|Project file|template in source|
|------------|------------------|
|README.md|https://github.com/chrisenytc/slush-generator/blob/master/templates/README.md|
|Contribution Guide|https://github.com/chrisenytc/slush-generator/blob/master/templates/CONTRIBUTING.md|
|Change log|https://github.com/chrisenytc/slush-generator/blob/master/templates/CHANGELOG|


The slushfile.js contents:

```js
/*
 * slush-slush-node-module
 * https://github.com/sameeri/slush-slush-node-module
 *
 * Copyright (c) 2015, Sameeri Marryboyina
 * Licensed under the MIT license.
 */

'use strict';

var gulp = require('gulp'),
    install = require('gulp-install'),
    conflict = require('gulp-conflict'),
    template = require('gulp-template'),
    rename = require('gulp-rename'),
    _ = require('underscore.string'),
    inquirer = require('inquirer'),
    path = require('path');

function format(string) {
    var username = string.toLowerCase();
    return username.replace(/\s/g, '');
}

var defaults = (function () {
    var workingDirName = path.basename(process.cwd()),
      homeDir, osUserName, configFile, user;

    if (process.platform === 'win32') {
        homeDir = process.env.USERPROFILE;
        osUserName = process.env.USERNAME || path.basename(homeDir).toLowerCase();
    }
    else {
        homeDir = process.env.HOME || process.env.HOMEPATH;
        osUserName = homeDir && homeDir.split('/').pop() || 'root';
    }

    configFile = path.join(homeDir, '.gitconfig');
    user = {};

    if (require('fs').existsSync(configFile)) {
        user = require('iniparser').parseSync(configFile).user;
    }

    return {
        appName: workingDirName,
        userName: osUserName || format(user.name || ''),
        authorName: user.name || '',
        authorEmail: user.email || ''
    };
})();

gulp.task('default', function (done) {
    var prompts = [{
        name: 'appName',
        message: 'What is the name of your project?',
        default: defaults.appName
    }, {
        name: 'appDescription',
        message: 'What is the description?'
    }, {
        name: 'appVersion',
        message: 'What is the version of your project?',
        default: '0.1.0'
    }, {
        name: 'authorName',
        message: 'What is the author name?',
        default: defaults.authorName
    }, {
        name: 'authorEmail',
        message: 'What is the author email?',
        default: defaults.authorEmail
    }, {
        name: 'userName',
        message: 'What is the github username?',
        default: defaults.userName
    }, {
        type: 'confirm',
        name: 'moveon',
        message: 'Continue?'
    }];
    //Ask
    inquirer.prompt(prompts,
        function (answers) {
            if (!answers.moveon) {
                return done();
            }
            answers.appNameSlug = _.slugify(answers.appName);
            gulp.src(__dirname + '/templates/**')
                .pipe(template(answers))
                .pipe(rename(function (file) {
                    if (file.basename[0] === '_') {
                        file.basename = '.' + file.basename.slice(1);
                    }
                }))
                .pipe(conflict('./'))
                .pipe(gulp.dest('./'))
                .pipe(install())
                .on('end', function () {
                    done();
                });
        });
});

```

Most of the code looks like that of [sample slushfile](https://github.com/slushjs/slush#sample-slushfile). The questions seem to setup the `package.json`. 

##### Observations

###### Code Organization
I like that it is super simple and follows some good open source practices.
However, the slushfile code organization could be better.
[Jesse Harlin](https://github.com/the-simian) has made a couple of great posts on slush generator code organization. 

   * [Organizing A Slush Generator Part 1 : Structure](http://simiansblog.com/2015/04/05/Organizing-A-Slush-Generator-Part-1/)

  * [Organizing A Slush Generator Part 2 : Testing And creating Default Answers](http://simiansblog.com/2015/04/24/Organizing-A-Slush-Generator-Part-2/)

I like clean code and am totally on page with Jesse. The code that is generated by slush-generator can be a little better organized in terms of concepts, and responsibilities.

The slush generator code in the slush-generator slushfile, basically has 4 things.

* A questions object
* An object to hold defaults for questions
* Modification of the answer object, by adding/modifying properties. These properties are used in the template function.
* gulp task that generates the project scaffold

###### Sub generator creation

The generator could also facilitate sub-generator creations. Currently the slush-generator does not. 

We will go ahead and create a `generator` generator and include these practices. :)


