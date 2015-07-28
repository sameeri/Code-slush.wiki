
#### Templating

If you have ever used lodash/underscore, these libraries have a special string templating method [template](https://lodash.com/docs#template). The template method is highly sophisticated.

```js
var templateString = 'Hello <%= name %>';
var compiled = _.template(templateString);

var greeting = compiled({name: 'Sameeri Marryboyina'});
```

Here, we create a template string with special placeholders. `<%= property%>`. This is called a "interpolate" delimiter in lodash. The _.template method return a compiled function. We can pass an object with property name, and the compiled function will build a string for us. "Hello Sameeri Marryboyina" would be the value of greeting.

Most files are text files. They are huge string blocks. This idea of string interpolation can be applied to files that contain plain text. Files that have such placeholders are called template files. Template files are placeholder files. They contain special text that will be filled in with actual text. Project files, Project directory structure, code files can be templated out. Essentially, the idea of having project templates, and template files is to identify "repeated usage" and automate to generate the actual files, so you do not have to repeat yourself. 

Template Files are usually stored in a `templates` folder in a slush generator. This is not a requirement, just a common pattern. 

Let us go ahead and make our basic generator do something. Write out a README.md file based on a template.

Our template file is going to be really simple. 

In the templates folder, we shall create a `README.md` file that has the following.

```markdown
<%= projectName%>
==========
```

We shall follow the [sample slush file](https://github.com/slushjs/slush#sample-slushfile) and write out our slush file.

```js
var gulp = require('gulp'),
    install = require('gulp-install'),
    conflict = require('gulp-conflict'),
    template = require('gulp-template'),
    inquirer = require('inquirer');

gulp.task('default', function (done) {
  inquirer.prompt([
    {type: 'input', name: 'projectName', message: 'What is the project name? ', default: 'Project Awesome'},
    {type: 'confirm', name: 'moveon', message: 'Continue?'}
  ],
  function (answers) {
    if (!answers.moveon) {
      return done();
    }
    gulp.src(__dirname + '/templates/**')  
      .pipe(template(answers))                 
      .pipe(conflict('./'))                    
      .pipe(gulp.dest('./'))                   
      .pipe(install())                         
      .on('end', function () {
        done();                                
      })
      .resume();
  });
});
```


Using inquirer, we ask questions. Inquirer constructs an `answers` object that we pass to gulp-template plugin. Since we have the projectName property associated with the template file, the plugin can write out our project name.

Here, we do not even need to use gulp-install, but is included for a complete example.

If we install our dependencies and run our slush generator yet again,

```sh
$ npm install gulp-install gulp-conflict gulp-template inquirer --save-dev

$ slush basic-generator
[slush] Using slushfile c:\Program Files\nodejs\node_modules\slush-basic-generat
or\slushfile.js
[12:16:22] Starting 'basic-generator:default'...
? What is the project name?  Gladiator
? Continue? Yes
[12:16:28] [conflict] Creating README.md
[12:16:28] Finished 'basic-generator:default' after 5.26 s
[slush] Scaffolding done

$ ls
README.md

```

Gladiator should be written out to the README.md file! Awesomeness.
