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

The file in the codebase that we are interested in is [bin/slush.js](https://github.com/slushjs/slush/blob/master/bin/slush.js). 

I do a little code organization to make it apparent in which order the functions are first invoked.

```js

```

