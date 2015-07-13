`slush` has a very simple CLI. You install globally and run it! That's all. 
Let's go and get some slush wisdom. We would be reading [slush's code](https://github.com/slushjs/slush) to do this.

To use slush, We need to install slush globally.

```sh
$ npm install slush -g
C:\Users\sameeri\AppData\Roaming\npm\slush -> C:\Users\sameeri\AppData\Roaming\npm\node_modules\slush\bin\slush.js
slush@1.1.1 C:\Users\sameeri\AppData\Roaming\npm\node_modules\slush
├── pretty-hrtime@0.2.2
├── archy@0.0.2
├── minimist@0.1.0
├── chalk@0.4.0 (has-color@0.1.7, ansi-styles@1.0.0, strip-ansi@0.1.1)
├── liftoff@0.10.0 (extend@1.2.1, minimist@0.0.10, resolve@0.6.3, findup-sync@0.1.3)
├── gulp-util@2.2.20 (lodash._reinterpolate@2.4.1, minimist@0.2.0, vinyl@0.2.3, chalk@0.5.1, lodash.template@2.4.1, through2@0.5.1, multipipe@0.1.2, dateformat@1.0.11)
└── glob@4.0.6 (inherits@2.0.1, graceful-fs@3.0.8, once@1.3.2, minimatch@1.0.0)
```

That was Easy Peasy! 

slush has some dependencies. Among those are, [minimist](https://github.com/substack/minimist) and [liftoff](https://github.com/substack/minimist), two awesome node modules to help one create command line interfaces.

To run slush:

```sh
$ slush
[slush] Installed generators
```

Slush tries to find any installed slush generators. We have none.

Let's try to find slush's version.

```sh
$ slush -v
[slush] 1.1.1

$ slush --version
[slush] 1.1.1
```

Okay! Normal behavior. Nothing too fancy. 

Can we get any help on slush options?

```sh
$ slush --help
[slush] Installed generators
```
Apparently Not! 

Infact, the only option we can pass is `-v` or `--version`. 

Let's install a simple generator to test out the system. We shall use [slush-node](https://www.npmjs.com/package/slush-node), a generator that let's us build node modules with best practices setup. slush generators need to be installed globally as well.

```sh
npm install slush-node -g
$ npm install slush-node -g                                                     
slush-node@0.2.1 C:\Users\sameeri\AppData\Roaming\npm\node_modules\slush-node   
├── gulp-rename@1.2.2                                                           
├── iniparser@1.0.5                                                             
├── underscore.string@2.3.3                                                     
├── gulp-install@0.1.8 (which@1.1.1, through2@0.4.2, gulp-util@2.2.20)          
├── gulp-template@0.1.2 (through2@0.5.1, gulp-util@3.0.6, lodash@2.4.2)         
├── gulp@3.5.6 (pretty-hrtime@0.2.2, deprecated@0.0.1, archy@0.0.2, chalk@0.4.0,
 semver@2.3.2, orchestrator@0.3.7, gulp-util@2.2.20, vinyl-fs@0.1.4, liftoff@0.9
.8)                                                                             
├── inquirer@0.4.1 (mute-stream@0.0.4, through@2.3.8, async@0.2.10, readline2@0.
1.1, lodash@2.4.2, cli-color@0.2.3)                                             
└── gulp-conflict@0.1.2 (diff@1.4.0, through2@0.4.2, gulp-util@2.2.20, inquirer@
0.5.1)                                                                          
```

If we run slush again, we can see that it lists out slush-node.

```sh
$ slush
[slush] Installed generators
[slush] ├── node (0.2.1)
[slush] └── node (0.2.1)
```

Something to observe here..

slush on my machine got installed onto `C:\Users\sameeri\AppData\Roaming\npm\node_modules\slush`.
slush-node got installed into `C:\Users\sameeri\AppData\Roaming\npm\node_modules\slush-node`.

We can run slush as a command, however we cannot run slush-node.

```sh
$ slush-node
sh.exe": slush-node: command not found
```

Although, both slush and slush-node are both npm modules, there is a very small difference between the two.

slush has the [bin](https://docs.npmjs.com/files/package.json#bin) property specified in it's [package.json](https://github.com/slushjs/slush/blob/master/package.json) file with a reference to a file in the bin folder.

```json
 "bin": {
    "slush": "./bin/slush.js"
  }
```

We can run an installed generator using `slush <generator>` command. Although slush-node is the name of the node module, we only use the part after `slush-`. That is we run `slush node` and NOT `slush slush-node`.This is a convention. All slush generators are named such. They have a "slush-" prefix.

```sh
$ slush node
[slush] Using slushfile C:\Users\sameeri\AppData\Roaming\npm\node_modules\slush-node\slushfile.js
[18:37:02] Starting 'node:default'...
[?] What the module name? (slush)
```

slush finds the generator and tries to run it. Awesome! Let's go find out how.

To learn about slush let's clone slush first and run `npm link`. 

```sh
$ git clone https://github.com/slushjs/slush.git
Cloning into 'slush'...
remote: Counting objects: 2109, done.
remote: Total 2109 (delta 0), reused 0 (delta 0), pack-reused 2109
Receiving objects: 100% (2109/2109), 521.32 KiB | 0 bytes/s, done.
Resolving deltas: 100% (1153/1153), done.
Checking connectivity... done.

$ npm link
npm WARN engineStrict Per-package engineStrict (found in this package's package.json)
npm WARN engineStrict won't be used in npm 3+. Use the config setting `engine-strict` instead.
C:\Users\sameeri\AppData\Roaming\npm\slush -> C:\Users\sameeri\AppData\Roaming\npm\node_modules\slush\bin\slush.js
C:\Users\sameeri\AppData\Roaming\npm\node_modules\slush -> c:\sameeri\slush
```

We can now make modifications to the code locally, and see slush's behavior.

The file in the codebase that we are interested in is [bin/slush.js](https://github.com/slushjs/slush/blob/master/bin/slush.js). 

I do a little code organization to make it apparent in which order the functions are first invoked.

```js
#!/usr/bin/env node

'use strict';
var gutil = require('gulp-util');
var prettyTime = require('pretty-hrtime');
var glob = require('glob');
var path = require('path');
var chalk = require('chalk');
var archy = require('archy');
var Liftoff = require('liftoff');
var taskTree = require('../lib/taskTree');
var log = require('../lib/log');
var slushPackage = require('../package');


var argv = require('minimist')(process.argv.slice(2));

var versionFlag = argv.v || argv.version;
var params = argv._.slice();

var generatorAndTasks = params.length ? params.shift().split(':') : [];
var generatorName = generatorAndTasks.shift();

if (!generatorName) {
  if (versionFlag) {
    log(slushPackage.version);
  } else {
    logGenerators(getAllGenerators());
  }
  process.exit(0);
}

var generator = getGenerator(generatorName);

if (!generator) {
  log(chalk.red('No generator by name: "' + generatorName + '" was found!'));
  log(chalk.red('Try installing it with `npm install -g slush-' + generatorName + '` first.'));
  process.exit(1);
}

// Setting cwd and slushfile dir:
argv.cwd = process.cwd();
argv.slushfile = path.join(generator.path, 'slushfile.js');
argv._ = generatorAndTasks;

var cli = new Liftoff({
  processTitle: 'slush',
  moduleName: 'gulp',
  configName: 'slushfile'
  // completions: require('../lib/completion') FIXME
});

cli.on('require', function(name) {
  gutil.log('Requiring external module', chalk.magenta(name));
});

cli.on('requireFail', function(name) {
  gutil.log(chalk.red('Failed to load external module'), chalk.magenta(name));
});

cli.launch(handleArguments, argv);


function logGenerators(generators) {
  var tree = {
    label: 'Installed generators',
    nodes: generators.map(function (gen) {
      return {label: gen.name + (gen.pkg.version ? chalk.grey(' (' + gen.pkg.version + ')') : '')};
    })
  };
  archy(tree).split('\n').forEach(function(v) {
    if (v.trim().length === 0) return;
    log(v);
  });
}


function getAllGenerators () {
  return findGenerators(getModulesPaths());
}

function findGenerators (searchpaths) {
  return searchpaths.reduce(function (arr, searchpath) {
    return arr.concat(glob.sync('{@*/,}slush-*', {cwd: searchpath, stat: true}).map(function (match) {
      var generator = 
          {
              path: path.join(searchpath, match), 
              name: match.replace(/(?:@[\w]+[\/|\\]+)?slush-/, ""), 
              pkg: {}
          };
      try {
        generator.pkg = require(path.join(searchpath, match, 'package.json'));
      } catch (e) {
      }
      return generator;
    }));
  }, []);
}

function getModulesPaths () {
  if (process.env.NODE_ENV === 'test') {
    return [path.join(__dirname, '..', 'test')];
  }
  var sep = (process.platform === 'win32') ? ';' : ':';
  var paths = [];

  if (process.env.NODE_PATH) {
    paths = paths.concat(process.env.NODE_PATH.split(sep));
  } else {
    if (process.platform === 'win32') {
      paths.push(path.join(process.env.APPDATA, 'npm', 'node_modules'));
    } else {
      paths.push('/usr/lib/node_modules');
    }
  }

  paths.push(path.join(__dirname, '..', '..'));
  paths.push.apply(paths, require.main.paths);
  return paths.filter(function(path, index, all){
    return all.lastIndexOf(path) === index;
  });
}

function getGenerator (name) {
  return getAllGenerators().filter(function (gen) {
    return gen.name === name;
  })[0];
}

function handleArguments(env) {

  console.log("Environment that liftoff provides", env);
    
  var argv = env.argv;
  var tasksFlag = argv.T || argv.tasks;
  var tasks = argv._;
  var toRun = tasks.length ? tasks : ['default'];
  var args = params;

  if (versionFlag) {
    log(slushPackage.version);
    if (env.modulePackage) {
      gutil.log(env.modulePackage.version);
    }
    if (generator.pkg.version) {
      console.log('[' + chalk.green('slush-' + generator.name) + '] ' + generator.pkg.version);
    }
    process.exit(0);
  }

  if (!env.modulePath) {
    gutil.log(chalk.red('No local gulp install found in'), chalk.magenta(generator.path));
    log(chalk.red('This is an issue with the `slush-' + generator.name + '` generator'));
    process.exit(1);
  }

  if (!env.configPath) {
    log(chalk.red('No slushfile found'));
    log(chalk.red('This is an issue with the `slush-' + generator.name + '` generator'));
    process.exit(1);
  }

  require(env.configPath);
  log('Using slushfile', chalk.magenta(env.configPath));

  var gulpInst = require(env.modulePath);
  gulpInst.args = args;
  logEvents(generator.name, gulpInst);

  if (process.cwd() !== env.cwd) {
    process.chdir(env.cwd);
    gutil.log('Working directory changed to', chalk.magenta(env.cwd));
  }

  process.nextTick(function() {
    if (tasksFlag) {
      return logTasks(generator.name, gulpInst);
    }
    gulpInst.start.apply(gulpInst, toRun);
  });
}

function logTasks(name, localGulp) {
  var tree = taskTree(localGulp.tasks);
  tree.label = 'Tasks for generator ' + chalk.magenta(name);
  archy(tree).split('\n').forEach(function(v) {
    if (v.trim().length === 0) return;
    gutil.log(v);
  });
}

// wire up logging events
function logEvents(name, gulpInst) {
  gulpInst.on('task_start', function(e) {
    gutil.log('Starting', "'" + chalk.cyan(name + ':' + e.task) + "'...");
  });

  gulpInst.on('task_stop', function(e) {
    var time = prettyTime(e.hrDuration);
    gutil.log('Finished', "'" + chalk.cyan(name + ':' + e.task) + "'", 'after', chalk.magenta(time));
  });

  gulpInst.on('task_err', function(e) {
    var msg = formatError(e);
    var time = prettyTime(e.hrDuration);
    gutil.log("'" + chalk.cyan(name + ':' + e.task) + "'", 'errored after', chalk.magenta(time), chalk.red(msg));
  });

  gulpInst.on('task_not_found', function(err) {
    log(chalk.red("Task '" + err.task + "' was not defined in `slush-" + name + "` but you tried to run it."));
    process.exit(1);
  });

  gulpInst.on('stop', function () {
    log('Scaffolding done');
  });
}

// format orchestrator errors
function formatError(e) {
  if (!e.err) return e.message;
  if (e.err.message) return e.err.message;
  return JSON.stringify(e.err);
}
```

We shall take everything in parts.
 
#### slush as a node cli

Since slush is a cli, we have seen that the package.json's bin property contains a reference to bin/slush.js. Also the slush.js starts with the interpreter directive, the shebang line.

```js
#!/usr/bin/env node
```

References:

* [Building a CLI with npm](http://blog.npmjs.org/post/118810260230/building-a-simple-command-line-tool-with-npm)
* [package.json reference](https://docs.npmjs.com/files/package.json)
* [An interactive guide to package.json](http://browsenpm.org/package.json)


#### Parsing command line arguments
To parse the command line arguments, slush uses [minimist](https://github.com/substack/minimist).

```js
var argv = require('minimist')(process.argv.slice(2));

console.log('process.argv', process.argv);
console.log('minimist argv', argv);
```

`process.argv` gives us the command line arguments. This is an array, and the first two elements are node's path and slush's path.

```sh
$ slush node
process.argv [ 'c:\\Program Files\\nodejs\\node.exe',
  'c:\\Users\\sameeri\\AppData\\Roaming\\npm\\node_modules\\slush\\bin\\slush.js',
  'node' ]
```

We want everything after the first two elements and so pass `process.argv.slice(2)` to minimist.

Minimist converts this into an object structure. 

```js
$ slush node -v
Minimist argv { _: [ 'node' ], v: true }
```
If an option such as `-v` or `--version` is passed minimist sets it as a boolean.
Also, minimist stores the parameters in the `_` property.

```js
var versionFlag = argv.v || argv.version;
var params = argv._.slice();
console.log('params', params);
var generatorAndTasks = params.length ? params.shift().split(':') : [];
console.log(`Generator and tasks', generatorAndTasks);
var generatorName = generatorAndTasks.shift();
console.log(`Generator name', generatorName );
console.log(`Generator and tasks after shifting', generatorAndTasks);
```

```sh
$ slush node:blah
generator and tasks [ 'node', 'blah' ]
Generator name node
Generator and tasks after shifting [ 'blah' ]
```

#### Algorithm if generator is not specified

If a generator is not specified
  If a version flag is specifed => show version information & exit
  Otherwise => log all generators & exit

```js
if (!generatorName) {
  if (versionFlag) {
    log(slushPackage.version);
  } else {
    logGenerators(getAllGenerators());
  }
  process.exit(0);
}
```

#### Algorithm if generator is specified, but not found

  > If generator is specified, but it is not found to be installed => Show error message and exit with error code.

```js
var generator = getGenerator(generatorName);
console.log('generator', generator);

if (!generator) {
  log(chalk.red('No generator by name: "' + generatorName + '" was found!'));
  log(chalk.red('Try installing it with `npm install -g slush-' + generatorName + '` first.'));
  process.exit(1);
}
```

Let's say we try to scaffold off of slush-angular. But slush-angular is not installed.

```sh
$ slush angular
generator undefined
[slush] No generator by name: "angular" was found!
[slush] Try installing it with `npm install -g slush-angular` first.
```

#### Algorithm if generator is specified, and a generator is found

> If a generator is specified and it is found, first create a new instance of [liftoff](https://www.npmjs.com/package/liftoff) and launch it with context.

```js
// Setting cwd and slushfile dir:
argv.cwd = process.cwd();
argv.slushfile = path.join(generator.path, 'slushfile.js');
argv._ = generatorAndTasks;

//console.log("Argv", argv);

var cli = new Liftoff({
  processTitle: 'slush',
  moduleName: 'gulp',
  configName: 'slushfile'
  // completions: require('../lib/completion') FIXME
});

cli.on('require', function(name) {
  gutil.log('Requiring external module', chalk.magenta(name));
});

cli.on('requireFail', function(name) {
  gutil.log(chalk.red('Failed to load external module'), chalk.magenta(name));
});

cli.launch(handleArguments, argv);
```js

Here first, some context information such as `cwd`, `slushfile.js` path and the `tasks` are being set up in `argv`. 

> slushfile.js path is generator's path + slushfile.js

We are setting up liftoff with the object. 
```json
 {processTitle: 'slush',
  moduleName: 'gulp',
  configName: 'slushfile'}
```

Next let's look at handleArguments to better understand what's going on!

> Note : The current slush uses version 0.10.0 of liftoff. The current version is 2.0.3. The API has changed since then. In v 0.10.0, the launch() method takes in a callback as the first argument and an argv as the second argument as is seen in slush's code. 


##### Algorithm if the switch -v is mentioned.
> If a generator is specified and it is found, in addition to slush's version, log the generator version as well & quit.

```sh
$ slush node -v        
[slush] 1.1.1          
[07:27:01] 3.5.6       
[slush-node] 0.2.1     
```
> If a generator is specified and it is found, and -v is not specified, see if gulp and slushfile are present in the generator path, otherwise, log an error and quit.

liftoff will try to find whatever that `slushfile` is referring to in the environment.argv object.
The slushfile property will be referencing the slushfile.js in the found generator's directory.
And liftoff will also try to find `gulp` installed in the generator's node modules.
 
That means, `gulp` module and `slushfile` module are necessary and we expect them to be found in the generator being run. 

##### Algorithm if the switch -T is mentioned.
>If a generator is specified and it is found, and both gulp, slushfile are present, if a `-T` switch is specified, log the available tasks.

```sh
$ slush node -T
[slush] Using slushfile C:\Users\sameeri\AppData\Roaming\npm\node_modules\slush-node\slushfile.js
[07:25:50] Tasks for generator node
[07:25:50] └── default
```

##### Algorithm if no switches are mentioned.
> Otherwise, require gulp and run start method and pass the task to run. If a task is specified, that will be run, otherwise default will be run.

To do this, gulp.start() method is called.

```js
function handleArguments(env) {

//  console.log("Environment that liftoff provides", env);
    
  var argv = env.argv;
  var tasksFlag = argv.T || argv.tasks;
  var tasks = argv._;
  var toRun = tasks.length ? tasks : ['default'];
  var args = params;

  if (versionFlag) {
    log(slushPackage.version);
    if (env.modulePackage) {
      gutil.log(env.modulePackage.version);
    }
    if (generator.pkg.version) {
      console.log('[' + chalk.green('slush-' + generator.name) + '] ' + generator.pkg.version);
    }
    process.exit(0);
  }

  if (!env.modulePath) {
    gutil.log(chalk.red('No local gulp install found in'), chalk.magenta(generator.path));
    log(chalk.red('This is an issue with the `slush-' + generator.name + '` generator'));
    process.exit(1);
  }

  if (!env.configPath) {
    log(chalk.red('No slushfile found'));
    log(chalk.red('This is an issue with the `slush-' + generator.name + '` generator'));
    process.exit(1);
  }

  require(env.configPath);
  log('Using slushfile', chalk.magenta(env.configPath));

  var gulpInst = require(env.modulePath);
  gulpInst.args = args;
  logEvents(generator.name, gulpInst);

  if (process.cwd() !== env.cwd) {
    process.chdir(env.cwd);
    gutil.log('Working directory changed to', chalk.magenta(env.cwd));
  }

  process.nextTick(function() {
    if (tasksFlag) {
      return logTasks(generator.name, gulpInst);
    }
    gulpInst.start.apply(gulpInst, toRun);
  });
}
```

That is so simple. Not too much. Nothing too fancy! This knowledge will help us in writing our generators.

The only thing that we have not discussed is how are generators found? 

That is also a simple thing to look into and we shall do it in a separate post.