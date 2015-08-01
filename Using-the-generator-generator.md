Let's say you work in the JavaScript world, and you are an `expert` in working with various frameworks. You look at the [slush generator catalog](http://slushjs.github.io/generators/#/) and the existing generators do not meet your expectations, needs. 

On a Sunday, you get sufficient coffee and at a stretch set out to create 50 types of slush generators. After the first two generators, you realize that since a slush generator project is a type of `code project`, it's a very good use case to have a slush generator to create other slush generators. You setup a pattern and write the slush generator-generator first and then your task of creating the 50 generators becomes much simpler. You reduce the `project setup overhead time` dramatically and at the end of the day pat yourself on the back.

A slush generator is a `node module`. It's a very specific type of node module. People don't require it and use it their application. They install it and run it with slush.

You create a generator, and `npm publish` it and voila, the whole world can use your generator to scaffold their projects now. 

Do I have to write a new `generator-generator` then? No, luckily for us, a very good [generator-generator](https://www.npmjs.com/package/slush-generator) already exists. You could use this, if you like it.

Let's go ahead and use this generator and see how it spits up a `generator` code-base.

Let's install the slush `generator` generator globally.

```sh
$ npm install -g slush-generator
```

Let us say we want to build a `node module generator`. There already is a [slush-node](https://www.npmjs.com/package/slush-node) but we want to make our own. Let's call it `slush-node-module`.
So that people can use it as `slush node-module` and create their node module.

```sh
$ mkdir slush-node-module
$ cd slush-node-module
```

I run the slush `generator` generator and answer the questions. Most of them i default out. Just fill in the description.

```sh
$ slush generator
[slush] Using slushfile C:\Users\sameeri\AppData\Roaming\npm\node_modules\slush-generator\slushfile.js
[08:57:03] Starting 'generator:default'...
? What is the name of your slush generator? slush-node-module
? What is the description? Slush generator to create node modules
? What is the version of your slush generator? 0.1.0
? What is the author name? Sameeri Marryboyina
? What is the author email? smarryboyina@telogical.com
? What is the github username? sameeri
? Choose your license type: MIT
? Continue? (Y/n)
[08:59:03] [conflict] Keeping
[08:59:03] [conflict] Keeping CHANGELOG
[08:59:03] [conflict] Keeping CONTRIBUTING.md
[08:59:03] [conflict] Keeping LICENSE
[08:59:03] [conflict] Keeping README.md
[08:59:03] [conflict] Keeping .gitignore
[08:59:03] [conflict] Keeping .npmignore
[08:59:03] [conflict] Keeping .travis.yml
[08:59:03] [conflict] Keeping package.json
[08:59:03] [conflict] Keeping slushfile.js
[08:59:03] [conflict] Keeping templates
[08:59:03] [conflict] Keeping templates\.gitkeep
npm WARN package.json slush-slush-node-module@0.1.0 No license field.

```
Writes some files and installs a bunch of node modules.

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





