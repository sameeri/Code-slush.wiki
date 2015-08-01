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

Firstly, i want to inspect what kind of structure this `generator` generator has spit out and also i would like to go and read the [slush-generator code](https://github.com/chrisenytc/slush-generator) and understand how this author thinks about a generator setup and do i like it or not.



