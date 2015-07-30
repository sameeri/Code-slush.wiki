#### Project files

A code project would have 
 * Code files
 * Project files

Depending on the type of project you create - a module/library, a Web Api, a full stack web application, a CLI, a mobile application, a desktop app, an embedded program:

* You would choose suitable language, frameworks, libraries and tools.
* You would setup a project structure. 

Also depending on the type of process/workflow, you have choices of tools, and based on the choice you made, you could end up having certain types of files in your project structure.

This is a direct correlation. 

For example, 
 * A `gulpfile.js` if you choose `gulp` as your build tool.
 * If you use `Travis` as your build server, you will have a travis.yml file in your project.
 * A .gitignore, if you use git
 * Something that runs in a node environment, would need a `package.json`

Your project files reflect the process & the tool choices.

The essence of any scaffolding utility is to identify what would go into a project and establish a template so that the overhead of setting up a new project is minimal. That's all. Also, the point of having a scaffold in place for a team or for the world in general, is to say, for example:

> "We think that a full stack Express application should be organized in this fashion and use these processes. This is our opinion and you can use our template if you like it. Or setup your own."

So when building a scaffolding utility for a certain kind of project, you establish some choices. 

#### Common project files

Some common project files i've seen in the JS world.

 * .editorconfig
 * .gitignore
 * package.json
 * .jshintrc
 * .npmignore
 * travis.yml
 * gulpfile.js
 * protractor-conf.js

#### Templating project files

Most project files will be essentially same for each project. Only certain files would probably need to depend on the project.

For example, a package.json has some values that depends on the project: name, author, github url etc.

When we have an existing project, and you want to build a new one similar to the current one, and you are going to build many more such projects, you have a use case for a scaffolding utility. 

You comb through your project and see what kind of files would need to be templated out and you will find most project files will be the same but some like package.json would be templated.






