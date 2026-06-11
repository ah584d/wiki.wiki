Save global preferences in
cat ~/Library/Application\ Support/Code/User/settings.json
in you want the customisations to apply to all your instances of vscode
```
{
    "workbench.colorTheme": "Visual Studio Dark",
    "files.autoSave": "afterDelay",
    "editor.renderWhitespace": "all",
    "editor.insertSpaces": false,
	"editor.detectIndentation": false,
	"window.zoomLevel": 0,
	"git.autofetch": true,
	"git.confirmSync": false,
	"vsicons.projectDetection.autoReload": true,
	"update.mode": "none",
	"editor.fontSize": 13,
	"search.showLineNumbers": true,
	"veracode.Auto-Scan on Save": false,
	"editor.suggestSelection": "first",
	"files.exclude": {
		"**/*.js : {\"when\": \"$(basename).ts\"}": true,
		"**/*.js.map": true
	},
	"typescript.tsdk": "./node_modules/typescript/lib",
	"http.proxy": "http://my_domain.com:8080/",
	"eslint.alwaysShowStatus": true,
	"eslint.experimental.incrementalSync": true,
	"eslint.lintTask.enable": true,
	"eslint.validate": [
		"javascript",
		"javascriptreact",
		"html",
		"typescriptreact"
	],
	"eslint.options": {
		"extensinons": [".ts", ".js", ".tsx", ".jsx"],
	},
	"eslint.runtime": "node",
	"workbench.iconTheme": "vscode-icons",
        "workbench.colorCustomizations": {
              "tab.activeBorderTop": "#45e207", // Active Tab Top Highlighting
              "tab.activeBackground": "#e55c0c"
        },
        "breadcrumbs.enabled": true

}
```
launch.json
```
{
  // Use IntelliSense to learn about possible attributes.
  // Hover to view descriptions of existing attributes.
  // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
  "version": "0.2.0",
  "configurations": [
    { "name": "Attach to bundle ios", "request": "attach", "type": "reactnative", "cwd": "${workspaceFolder}" },
    {
      "type": "node",
      "request": "launch",
      "name": "Jest Current File",
      "program": "${workspaceRoot}/node_modules/.bin/jest",
      "args": ["${relativeFile}"],
      "console": "integratedTerminal",
      "internalConsoleOptions": "neverOpen"
    },
    {
      "type": "node",
      "request": "launch",
      "name": "Jest All",
      "program": "${workspaceRoot}/node_modules/.bin/jest",
      "args": ["--runInBand"],
      "console": "integratedTerminal",
      "internalConsoleOptions": "neverOpen"
    }
  ]
}
```

* Snippets => Code => Preferences => Configure User Snippets => create globelSnipperFile
```
"Debug console": {
		"scope": "javascript,typescript,javascriptreact, typescriptreact",
		"prefix": ["cl"],
		"body": ["console.log(`====> DEBUG ${CLIPBOARD/[^0-9^a-z]//gi}: `, ${CLIPBOARD}$1);"],
		"description": "DEBUG LOG"
	  }
```  
* Recommended plugins:
   - CSS Flexbox Cheatsheet
   - ESLint
   - Git History
   - GitLens — Git supercharged
   - import cost
   - glean
   - Jest Runner
   - Live Share
   - LottieFiles for VSCode
   - lottie viewer
   - svg preview
   - Move TS and JS - Move TypeScript/JS files and update relative imports
   - Peacock
   - Prettier - Code formatter
   - React Native Tools
   - SonarLint
   - syntax Xcode Project Data
   - Unused CSS Classes for JavaScript/Angular/React
   - vscode-icons
   - Color Highlight
   - better comments
   - cocoapods snippets
   - syntax xcode project data
   - code spell checker
   - Path Intellisense
   - Tailwind CSS IntelliSense 
   - svg gallery
   - codesnap (custom parameters: https://github.com/kufii/CodeSnap?tab=readme-ov-file)


* vertical Selection
  - holding down Shift + Alt , then click and drag with the mouse

* collapse functions
  - Use : Ctrl + K + 0 to fold all Ctrl + K + J to unfold all.

* Remove Unused Imports command
   - Options + shift + O

* Intellisense
   - Options + esc

### Create a plugin
 - Login to Azure Devops, not regular Azure portal
 - https://aex.dev.azure.com/me 
 - create a new organization, the project
 - create new personal access token, and in Scopes select Marketplace [acquire, manage]
 - copy your token and go to: https://marketplace.visualstudio.com/manage
 - follow instructions : https://marketplace.visualstudio.com/manage/publishers/id_of_your_publisher
 - see script in https://github.com/ah584d/vscode-plugin-pr-status/blob/main/package.json
   - `pnpm build`
   - `pnpm publish:login` [here you will be asked to paste the key that you generated in website https://aex.dev.azure.com/me]
   - `pnpm publish`
   