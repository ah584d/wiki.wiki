### Global commands
* list npm globally installed on computer
  - npm list -g --depth=0

* npm cache clean --force

* npm i -g npm@latest

* check who imported a lib in node_modules:
  - npm ls --only=production <lodash>

* install npm
  - npm i -g npm
  - npm i -g npm@latest
  - npm update -g npm

* install custom npm from git + branch
 - npm i --save ah584d/RNSwipeButton#master -d

* init project
 - npm init :creates an empty json file

* list npm globally installed on computer
  - npm list -g --depth=0

* check different versions of same lib
  - npn ls my_lib_name
*  npm tree
  - npm list --depth=2
  - npm ls graceful-ls

* uninstall global package
  - npm uninstall -g jshint

* install local repository into another repo:
  - npm install [--save] ../my-local-repo

  or :
  - "scripts": {
          "preinstall": "npm install ../my-own-module/"
	}


### Publish lib
* npm login
* https://snyk.io/blog/best-practices-create-modern-npm-package/

#### Test locally your lib

1. Define into your package.json, the followings entries in order to point out to the first entry file. 
```
"main": "dist/index.js",
"typings": "dist/index.d.ts",
```

2. In tsconfig.json make sure your are flattening the content of dist folder
```
{
  "compilerOptions": {
    "module": "commonjs",
    "declaration": true,
    "removeComments": true,
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "allowSyntheticDefaultImports": true,
    "resolveJsonModule": true,
    "target": "es2017",
    "sourceMap": true,
    "outDir": "./dist",   <----
    "baseUrl": "./src",   <----
    "incremental": true,
    "allowJs": true,
    "skipLibCheck": true,
    "noEmit": false
  },
  "include": ["src/**/**.*"],
  "exclude": ["node_modules", "**/*.spec.ts"]
}
```
3. then define another tssconfig.build.json file for builds:

```
{
  "extends": "./tsconfig.json",
  "exclude": ["node_modules", "test", "**/*spec.ts", "src/mocks"],
}
```
  -  and run the packaging:
```
tsc -p tsconfig.build.json
```

This will create your dist folder with all the file *.js and *.d.ts

Once it is done you need to pack your package to check it:
Run from the folder of the client which will consume your lib:
```
npm install $(npm pack /Users/xxxx/Documents/native-common-package/client-packages | tail -1)
```
the command npm pack will take only files from dist folder

4. Once it works you can publish:

* npm version patch
* npm publish
* list available packages
 - npm view mypack-name versions
* unpublish specific verion
  - npm unpublish <package-name>@<version>

### Troubleshooting
 * Cannot npm install due to node-gyp: binding.gyp not found
  - npm config set node_gyp "C:\Users\myUser\AppData\Roaming\nvm\v16.14.2\node_modules\node-gyp\bin"