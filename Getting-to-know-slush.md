First let's read [slush documentation](https://github.com/slushjs/slush#slush---). It's not much. 

To summarize:
#### About slush

* [slush](http://slushjs.github.io/#/) is a scaffolding system. 
* It's like [Yeoman](http://yeoman.io/), and was created to replace Yeoman. 
* It's built on top of existing systems and doesn't do anything new or fancy.
* It uses [gulp]() for project scaffolding.
* It tries to locate installed slush generators.
* It tries to run the found generator using [liftoff](https://www.npmjs.com/package/liftoff).
* We need to install `slush` globally.
* We need to install `slush generators` globally as well.

#### About slush generators

* A slush generator is an npm package.
* It follows the convention of `slush-<packageName>` as the package name. (`name` property of the package.json)
* It contains a `slushfile.js` 
* The `package.json` has `slushgenerator` as a keyword.
* `gulp` should be mentioned as a `dependency`
* Slush generators need to be installed as global npm modules, because slush tries to find it at the global level.

#### When creating a slush generator

* Name your generator with the convention `slush-<name>`.
* Install `gulp` and `gulp plugins` as ordinary dependencies.
* Add `slushgenerator` as a keyword in the package.json
* Create a `slushfile.js`. This is going to be run by gulp. So think of it as a gulpfile.

#### To mimic a `yeoman generator` behavior

Use the following node modules to behave like a yeoman generator.

|Behavior|Dependency|
|--------|----------|
|Asking user questions|[Inquirer](https://github.com/SBoudrias/Inquirer.js)|
|Templating|[gulp-template](https://www.npmjs.com/package/gulp-template)|
|Install npm & bower packages after a project is scaffolded out|[gulp-install](https://www.npmjs.com/package/gulp-install)|
|Prompt for overwriting files, during regeneration.|[gulp-conflict](https://www.npmjs.com/package/gulp-conflict)|


#### Slush usage

|Command|Behavior|
|-------|--------|
|`npm install -g slush`|Install slush|
|`slush`|List all installed slush generators|
|`slush -v`, `slush --version`|Get slush version info|
|`slush <generator>`|Run an installed slush generator|
|`slush <generator>[:<tasks>] [<args>]`|Run a task, ex: slush goSlush : AwesomeComponent|

> Note: When we run `slush <generator>`, it runs the `default` task defined in the slushfile.



 
