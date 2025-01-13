## Overview 

As described at [[Web Access]] and [[Web Team Interface Implementation]], the PC&sup2; **WTI-UI project** implements a client (browser)-side component which communicates with the WTI Server (which in turn communicates with the PC&sup2; server).  The browser client-side code is implemented as an [Angular](https://angular.dev/) project; as of PC&sup2; Version 9.9, the WTI-UI project is based on [Angular V16](https://v16.angular.io/docs).
(See [[WTI UI Angular Project Structure]] and [[WTI UI Project Implementation Details]] for information on the organization of the WTI-UI project.)

The WTI-UI Angular modules are written in [TypeScript](https://www.typescriptlang.org/), which is a superset of JavaScript.
One of the steps of building a PC&sup2; distribution involves building the WTI-UI project, which in turn involves converting the Angular Typescript code into JavaScript code which can be executed by a browser -- a process called _transpilation_.  The building of the WTI-UI project -- and hence the transpilation process -- occurs automatically as part of overall PC&sup2; distribution building process (see [[Development Environment]] and [[Building a PC2 Distribution]] for details).

## JavaScript vs. TypeScript
Browsers execute code which is written in JavaScript.
By default, the WTI-UI transpilation process converts the Angular TypeScript code into JavaScript code which has been both "_minified_" and "_uglified_" ("_minification_" is the process of removing extraneous information, such as whitespace and redundant delimiters, while "_uglification_" refers to a process for "obfuscating" code by making it harder -- though not impossible -- to read).   It is this "minified" and "uglified" code which is downloaded and executed by a browser when a team points the browser at the PC&sup2; "login" URL.

All modern browsers support built-in _debuggers_ which allow a developer, through use of the browser console, to do things like set breakpoints and "step through" the code being executed by the browser.  Unfortunately, stepping through uglified JavaScript code is a virtually impossible task; the "uglification" makes it extremely hard to understand what is happening in the code.

## Source Maps
### What are source maps?
A "_source map_" a file which explains (to the browser) the mapping between the actual JavaScript code being executed and the corresponding TypeScript code from which that JavaScript code was created via the transpilation process.  Once the browser is configured to understand the "source map", its debugger can display the original TypeScript code, including allowing things like setting breakpoints in the TypeScript code that automatically break at the corresponding (actual) JavaScript code executing in the browser.

### Creating Source Maps
The overall process of building the WTI-UI Angular application is controlled by the contents of a file named `angular.json`, which resides in the root WTI-UI project folder.  Source maps are not automatically created when the WTI-UI project is built (nor should they be; automatic generation of source mpas would potentially provide security holes because it would allow a contest team to very easily observe what happening in the browser as the WTI-UI code executes).  To instruct the PC&sup2; build process to generate source maps for the Angular code, the `architect>build>options` section of the `angular.json` file must be modified, as follows:

```json
      ...
      "architect": {
        "build": {
          "builder": "@angular-devkit/build-angular:browser",
          "options": {
            "outputPath": "dist/WTI-UI",
            "index": "src/index.html",
            "main": "src/main.ts",
            "polyfills": "src/polyfills.ts",
            "tsConfig": "src/tsconfig.app.json",
            "assets": [
              "src/favicon.ico",
              "src/assets"
            ],
            "styles": [
              "src/styles/styles.scss"
            ],
            "scripts": [],              <== Note added trailing comma
            "sourceMap": true,          <== These two lines must be added
            "optimization": false       <== in order to generate source maps
          },
      ...
```
Additional Notes:
- Developers should never "push" their updated `angular.json` file.  Doing so would result in public distributions of PC&sup2; containing source maps, which represent a potential security issue. The updated `angular.json` file which causes generation of source maps should be used only in the developer's local environment.
- The process which actually builds the WTI-UI project is actually invoked from the `build.xml` file _in the <u>WTI-API</u> project_ (that is, the WTI-UI project is never built by itself, but rather only built as part of building the overall WTI system, which is driven by the WTI-API `build.xml` file).  The WTI-UI build (invoked from the `ngbuild` target in the WTI-API `build.xml`) builds source maps (if enabled as described above) and stores them in the `dist` folder under the WTI-UI project.  However, when the WTI-UI build finishes, the WTI-API `build.xml` target named `collect` then immediately _moves_ the resulting map files from the WTI-UI `dist` folder to the WTI-API `build>WebContent>WTI-UI` folder.  
- A good test to verify that your system is generating source maps is to run the WTI-API build process (by executing `WTI-API>buildWTI.xml`, `WTI-API>package.xml`, or `pc2v9>package.xml`).  The result of any of these commands should be to produce several `.map` files in `WTI-API>WebContent>WTI-UI`.  


## Using Source Maps in Chrome
In order to use WTI-UI source maps (to do things like set breakpoints in TypeScript source, step into or over TypeScript method calls, etc.) the browser must be made aware of the source maps.  The following describes one successful set of steps to get this working in Chrome (version 131.0.6778.109 was used).  Other browsers should have similar (although not necessarily identical) steps.

1. Verify that your WTI distribution contains source maps (see above).
2. Enable Source Maps in Chrome DevTools:
* Open Chrome DevTools (Right-click on the page then select "Inspect").
* Go to Settings (Gear icon in the top right corner). 
* In the Sources section, enable (check) the following options:
  * Enable JavaScript source maps
  * Enable CSS source maps
3. Access WTI-UI Source Maps in DevTools:
* Start a PC&sup2; server.
* Start a WTI-API server.
* Enter the WTI URL in a browser (e.g. "http://localhost:8080")
* Navigate to the `Sources` panel in DevTools.

You should see the original TypeScript files (rather than the compiled/obfuscated JavaScript files) under "sources". 
You can set breakpoints and debug your Angular code directly in these files.

To set a breakpoint at the very start of the WTI-UI Angular code, select the "main.ts" source file and set a breakpoint on the line
```javascript
platformBrowserDynamic().bootstrapModule(AppModule)
```
Then refresh/reload the page.

Note: the current build of PC&sup2; includes a variable named `DEBUG_MODE`, defined in file `constants.ts` in the WTI-UI project as having the value 'true'.  There are numerous places in the Angular code which currently produce console output when DEBUG_MODE is `true`.  To disable this output, change the value of DEBUG_MODE to 'false' and rebuild the PC&sup2; project.





## See Also

* [[WTI UI Angular Project Structure]]
* [[WTI UI Project Implementation Details]]
* [[WTI UI Scoreboard Implementation]]
* [[Web Access]]
* [[Web Team Interface Implementation]]
* [[WTI API Project Implementation Details]]
* [[WTI‐API Server Code Debugging]]






