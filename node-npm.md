### Publish lib
* npm login

* To check locally:
```
into the lib define in package.json 

"main": "dist/index.js",
"typings": "dist/index.d.ts",

in order to point out to the first file entry

```
in tsconfig.json make sure your are flattening the content of dist folder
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

then run command:
```
tsc -p tsconfig.build.json
```
this will create your dist folder with all the file *.js and *.d.ts

Once it is done you need to pack your package to check it:
Run from the folder of the client which will consume your lib:
```
npm install $(npm pack /Users/ah584d/Documents/_GITWORK/myATT/myatt-native-common-package/client-packages/ssaf | tail -1)
```
One it is work you can publich:

* npm version patch
* npm publish

### Global commands
* list npm globally installed on computer
 -npm list -g --depth=0

* npm cache clean --force

* npm i -g npm@latest