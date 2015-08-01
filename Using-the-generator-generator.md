Let's say you work in the JavaScript world, and you are an `expert` in working with various frameworks. You look at the [slush generator catalog](http://slushjs.github.io/generators/#/) and the existing generators do not meet your expectations, needs. 

On a Sunday, you get sufficient coffee and at a stretch set out to create 50 types of slush generators. After the first two generators, you realize that since a slush generator project is a type of `code project`, it's a very good use case to have a slush generator to create other slush generators. You setup a pattern and write the slush generator-generator first and then your task of creating the 50 generators becomes much simpler. You reduce the `project setup overhead time` dramatically and at the end of the day pat yourself on the back.

A slush generator is a `node module`. It's a very specific type of node module. People don't require it and use it their application. They install it and run it with slush.

You create a generator, and `npm publish` it and voila, the whole world can use your generator to scaffold their projects now. 

Do I have to write a new `generator-generator` then? No, luckily for us, a very good [generator-generator](https://www.npmjs.com/package/slush-generator) already exists. You could use this, if you like it.

Let's go ahead and use this generator and see how it spits up a `generator` code-base.