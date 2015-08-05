Let's say you work in the JavaScript world, and you are an `expert` in working with various frameworks. You look at the [slush generator catalog](http://slushjs.github.io/generators/#/) and the existing generators do not meet your expectations, needs. 

On a Sunday, you get sufficient coffee and at a stretch set out to create 50 types of slush generators.

So you first set up the workflow. You ask yourself: "What do I need to do for a new generator?"

* Make a repository for your generator on github. 
* Write your code. 
* Test it locally. 
* npm publish it. 
* The whole world can now use your generator. 

After the first two generators, you realize that since a slush generator project is a type of `code project`, it's a very good use case to have a slush generator to create other slush generators. You setup a pattern and write the slush generator-generator first and then your task of creating the 50 generators becomes much simpler. You reduce the `project setup overhead time` dramatically and at the end of the day pat yourself on the back.

Do I have to write a new `generator-generator` then? No, luckily for us, a very good [generator-generator](https://www.npmjs.com/package/slush-generator) already exists. You could use this, if you like it.

Let's go ahead and use this generator and see how it spits up a `generator` code-base.

Let's install the slush `generator` generator globally.

```sh
$ npm install -g slush-generator
```

###### Identifying the goal

Let's say We want to build a `node module generator`. There already is a [slush-node](https://www.npmjs.com/package/slush-node) but we want to make our own. 

A slush generator itself is a `node module`. It's a very specific type of node module. People don't require it and use it their application. They install it and run it with slush.

You create a generator, and `npm publish` it and voila, the whole world can use your generator to scaffold their projects now. We will do that ourselves.

###### Naming

We need a name for our generator. How are people going to use it? 

Let's say we want to call it `slush-node-module`.

People can use it as `slush node-module` and create their node modules.

We could check http://slushjs.github.io/generators/#/ is a generator by this name already exists.

No, it doesn't? Good.

#### Setting up a git repository

Next, i create a github repository with the name i want to use for my generator.
I initialize it with a `README.md`, and choose `MIT` as my license type.
Great. I clone it on my machine to get started.

```sh
$ git clone git@github.com:sameeri/slush-node-module.git
$ cd slush-node-module
```
#### Scaffolding the generator from `slush-generator`

Awesome, now we are ready to rock and roll!!!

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

```sh
sameeri@SMARRYBOYINA /c/sameeri/slush-node-module
$ ls
CHANGELOG        LICENSE    node_modules  slushfile.js
CONTRIBUTING.md  README.md  package.json  templates

$ cd templates
$ ls
```

There are essentially project files, a templates directory with nothing in it, and the slushfile.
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
###### Observations

Most of the code looks like that of [sample slushfile](https://github.com/slushjs/slush#sample-slushfile). The only differences are
 * It has a defaults object and shows how we can grab username, working directory. 
 * It pulls out the questions object into it's own variable.
 * The questions seem to setup the `package.json` for our generator, which is great.
 * It uses gulp-rename in the pipeline to rename files.

#### Thinking about templates

Now the fun part. What do we want to give a developer when they scaffold off from our generator?
This is a brainstorming session for code organization & best practices.

I came up with this list of files for our node module. 
*Note the use of `_` as a prefix file for files like .gitignore, .editorconfig. Files with only extensions such as these are ignored. So we mark them specially, so that they can be read by `gulp.src`.

*`_.editorconfig`*

http://editorconfig.org/ 

Different users use different environments to work with JS files. My own team at work uses Brackets, Webstorm, Atom, vim.. Within a team, we want consistency.

The .editorconfig file will make sure that there's consistency despite the choice made for an editor.

*`gulpfile.js`*

Since a node module is code, we want to use a gulpfile for the build process. The gulpfile itself could have 2 tasks. `jsHint` and `mocha` based tests, thus establishing that we care for code, and code needs tests, and we write tests.

**Note that mocha is a choice i am making. A generator could provide the user multiple choices for a testing framework.**

*`travis.yml`*

[Travis CI](http://docs.travis-ci.com/user/getting-started/) is a Continuous Integration environment for github. projects. We want to know whether our build process is successful, and having an external environment.

*`index.js`*

Our code file. We shall have a simple module exported.

*`test/indexSpec.js`*

And our test file. We shall wrote a test against the index.js using Mocha.

*`README.md`*
 
The doc file.

*`_.gitignore`*

The gitignore file, for ignoring node_modules and editor specific folders that we do not wish to commit.

*`package.json`*

Most of our questions will target the package.json. This will be the most heavily templated file.

#### What questions should we ask during scaffolding?

Our questions largely depend on our templates. Since our generator is just a node module, the heavy templated file in our case is `package.json`.

We would be basically mimicing the `npm init` command and asking the same questions as it does. :)

```sh
$ npm init
This utility will walk you through creating a package.json file.
It only covers the most common items, and tries to guess sensible defaults.

See `npm help json` for definitive documentation on these fields
and exactly what they do.

Use `npm install <pkg> --save` afterwards to install a package and
save it as a dependency in the package.json file.

Press ^C at any time to quit.
name: (test)
version: (1.0.0)
description:
entry point: (index.js)
test command:
git repository:
keywords:
author:
license: (ISC)
About to write to c:\sameeri\test\package.json:
```

We will ask for name, version, description, git repository, author, keywords and flush out the package.json.



