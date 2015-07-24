#### Finding Generators

Looking back at [slush's code](),  we find 4 methods that deal with finding generators.

```js
function getGenerator (name) {
  return getAllGenerators().filter(function (gen) {
    return gen.name === name;
  })[0];
}

function getAllGenerators () {
  return findGenerators(getModulesPaths());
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

function findGenerators (searchpaths) {
  return searchpaths.reduce(function (arr, searchpath) {
    return arr.concat(glob.sync('{@*/,}slush-*', {cwd: searchpath, stat: true}).map(function (match) {
      var generator = {path: path.join(searchpath, match), name: match.replace(/(?:@[\w]+[\/|\\]+)?slush-/, ""), pkg: {}};
      try {
        generator.pkg = require(path.join(searchpath, match, 'package.json'));
      } catch (e) {
      }
      return generator;
    }));
  }, []);
}
``` 

* The `getAllGenerators()` method invokes getModulesPaths to find paths for the envrionment.
* The `getAllGenerators()` method invokes findGenerators() with the found paths passed to it.
* The `getModulePaths()` checks for NODE_ENV == test (or) if a NODE_PATH exists (or) `win32` platform. If none of these, then it assumes a *nix environment. It returns an array of paths.
* The `findGenerators()` searches all the paths found by getModulePaths() and tries to find folders that start
with "slush-". It returns an array of objects, which have a `name`, `path`, `pkg`.
* The `getGenerator()` method invokea getAllGenerators() and filters based on the generator name.

:)


