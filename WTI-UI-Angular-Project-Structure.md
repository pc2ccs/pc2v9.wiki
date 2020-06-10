## Overview 
As described at [[Web Access]] and [[Web Team Interface Implementation]], PC&sup2; supports browser access to a PC&sup2; contest through a component called the **Web Team Interface (WTI)**.  The WTI consists of two main elements:  the **WTI Server** and the **WTI Client**.  The WTI Server is implemented by a PC&sup2; project called **WTI-API** (see [[WTI API Project Implementation Details]]), while the WTI Client is implemented by the **WTI-UI** project.

As described at [[WTI UI Project Implementation Details]], the WTI-UI project implements the browser-side "front end" of the WTI project using [Angular](https://angular.io/).  Angular code is based on the so-called [MVVM architecture pattern](https://www.angularminds.com/blog/article/mvc-vs-mvp-mvvm.html).  (MVVM is a variant of the classical [MVC architecture pattern](https://www.tutorialspoint.com/mvc_framework/mvc_framework_introduction.htm); the primary difference is that in MVVM -- unlike MVC -- the Model and the View communicate directly with each other using a component called, rather uncreatively, the "ModelView".)  An Angular-based project uses Angular _modules_ and _components_ to define the various elements comprising the MVVM implementation.

The Angular modules implementing WTI-UI are contained in the folder **src/app** at the root of the PC&sup2; WTI-UI project. The topmost level of the WTI-UI Angular application is an Angular module (declared using an **_@NgModule_** directive) named **AppModule**, which is written in [TypeScript](https://www.typescriptlang.org/) and contained in file **src/app/app.module.ts**.  

AppModule imports the component modules comprising the WTI-UI interface from folder **src/app/modules**.  Sub-folders under **src/app/modules** contain Angular modules defining the various pages comprising the WTI-UI single-page application:  Login/Logout, Run Submission, Clarifications, Scoreboard, and Options.
Each of these modules is also written in TypeScript, defined using **_@NgModule_**, and stored in a corresponding sub-folder beneath **src/app/modules**.

Each element of the WTI-UI interface is comprised of several parts:
* An Angular _module_, demarcated by the Angular _**@NgModule**_ directive. 
* A set of _components_  

The rest of this article covers details on the organization of the WTI-UI Angular project modules.

## AppModule
In addition to importing the various single-page Angular modules mentioned above, AppModule imports several general-purpose WTI-UI Angular modules, including:
* **AppRoutingModule**, which handles connections between each of the AppModule main page components and the Angular modules which implement them.
* **SharedModule**, which collects together a variety of components (such as web page headers, footers, and pop-up dialogs) which are shared among multiple pages in the browser interface.

