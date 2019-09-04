This article contains various notes about using Eclipse for PC2 development. It is _not_ intended to be a tutorial on Eclipse; there are many such articles on the Internet.  Rather, these are hints about how to make things easier when using Eclipse to do PC2 development.

## Using Git Repositories in Eclipse

PC&sup2; code, documents, scripts, and other project elements are stored in Git repositories ("repos" for short). Since the primary development IDE used by the PC2 project developers is Eclipse, it is useful to have tools within Eclipse to manage Git repositories.

(Note that, having said the above, it is not strictly _necessary_ to use Eclipse to manage the PC2 Git repos; Git repo management can be done outside of Eclipse using the Git command line toolset. It's just more _convenient_ in many cases to do it within Eclipse.)

The primary tool for managing Git repos within Eclipse is the [_EGit_ Eclipse plugin](https://www.eclipse.org/egit/). See the PC2v9 [[EGit wiki page|Using EGit]] for hints on how to manage all your PC2v9 Git functions within Eclipse. 

## Eclipse Run Configurations

A common approach to testing new PC2 code developed in Eclipse is to open a command prompt (terminal window) and run the code using the appropriate commands (e.g. <code>pc2server</code>, <code>pc2admin</code>, etc.) from the command line.
However, after a while it becomes handier to create an Eclipse _**Run Configuration**_ to do those things for you (albeit inside Eclipse instead of as external processes).  

Run Configurations are created by selecting the file you want to run (e.g. <code>edu.csus.ecs.pc2.Starter</code>, which is the main starter class for almost all PC2 modules), right-clicking and selecting <code>Run As > Run Configurations</code>.  This allows you to define a new Run Configuration, give it a name and some configuration values, and then use the Run Configuration repeatedly every time you want to run that class.

For example, here are some Eclipse Run Configurations we use all the time:   

_**PC2V9ServerStarter**_, which is configured to run <code>edu.csus.ecs.pc2.Starter</code> with the arguments <code>--server --login s1 --contestpassword contest</code> (so, starts a Server and automatically logs in to it);

_**PC2V9ServerSumitHelloStarter**_, which runs <code>edu.csus.ecs.pc2.Starter</code> with the arguments <code>--server --load sumithello --login s1 --contestpassword contest</code> (so, starts a Server, automatically loads the sample "sumithello" contest so you have a fully-configure contest, and then logs in to the server);

_**PC2V9AdminStarter**_, which runs <code>edu.csus.ecs.pc2.Starter</code> with the arguments <code>--login r  --contestpassword contest</code> (so, starts an Admin client, and automatically logs in to it);

and _**PC2V9ClientStarter**_, which runs <code>edu.csus.ecs.pc2.Starter</code> with no program arguments (so, starts a client and uses the credentials you supply through the GUI to log in to it).

(Note:  all the above Run Configurations also have the following "VM argument": <code>-Djdk.crypto.KeyAgreement.legacyKDF=true</code>; see below.)  The command-line scripts automatically apply this argument; when you run from within Eclipse you have to provide it as part of the Run Configuration.)

Ultimately of course, you want to know that the code ALSO works correctly "from the command line the way a user is going to invoke it", so once you've done all the other testing you should always run one last set of tests from the command line...

## JUnit Tests

Most classes in PC2 have "JUnit tests" associated with them; these perform "unit testing" to insure the class does what it is supposed to do in a variety of situations.  All PC2 JUnit tests are stored under the <code>/test</code> folder, in a subpackage folder of the appropriate name.

JUnit tests should be created for all new classes added to PC2, and all existing JUnit tests should be run when code is changed.  To do that, select the <code>test</code> folder, right-click, and select <code>RunAs></code>   This should show you an additional "Run As" option:  <code>3 JUnit Test</code>.  Selecting "3 JUnit Test" will run all the JUnits defined in the <code>/test</code> folder.

One trick:  some of the JUnit tests are lengthy (they check things like timeout values).  You can run just the "Fast" JUnits by creating a JUnit Run Configuration in which you use the "Environment" tab to define an environment variable named <code>pc2fasttest</code> which has the value "any" (literally, any string will work; the variable just has to be defined and have a value).   Almost all the PC2 "lengthy" JUnits check for this environment variable and skip themselves if it's defined.  This cuts the total test time from something like typically 5 minutes to something like 2 minutes (depending on the machine).


## Java Crypto Algorithm and Eclipse Run Configurations

In January 2018, Oracle released a new version of Java (version 8 Build 161) that deprecated a certain Java encryption class (or more specifically, a certain encryption algorithm).  However, rather than do what was (and still is) "common practice" by leaving the offending class intact and just pointing people to the improved version (allowing them to choose whether to use it or not), they actually "hid" the algorithm.  This irritated a lot of people, especially since Oracle not only included this "fix" in the new 8.161 release of Java but they "back-ported" it to the new release of Java 7.  They also included it in the new Java 10 and Java 11 releases.

The issue had to do with the lack of sufficient security in the old cryptographic algorithm; we're not cryptography experts so we don't know the details; we suppose they probably had a justifiable business case for forcing people away from it for "security reasons"...

Bottom line: the result was that a lot of code around the world (including PC2) suddenly stopped working when people did something as simple as upgrade their Java installation.  

Fortunately, Oracle at least provided a "work-around":  they specified that if you included the argument 
<code>-Djdk.crypto.KeyAgreement.legacyKDF=true</code> on the JVM (**java** command) invocation, the code would continue to work with the "old" algorithm.
We spent the first three months of 2018 responding to people complaining that "PC2 is broken" (when in fact the issue was that they'd upgraded their Java).   We published a "fix" for the issue within about 10 days after it was first reported to us... but it took months to convince people they needed to upgrade their PC2 system to work with their new Java version (or else downgrade their Java)....

Bottom line:  if you are using Java 7 after about version 182 or Java 8 after version 161, or any later version of Java, to run a PC2 component, you need to include <code>-Djdk.crypto.KeyAgreement.legacyKDF=true</code>  on the **java** command line. 
The "fix" we implemented was that we added the <code>-Djdk.crypto.KeyAgreement.legacyKDF=true</code> argument to every script that starts a PC2 module.  

However, if  you are starting a PC2 module via some means OTHER than using one of the scripts in "./bin" -- for example, using an Eclipse "Run Configuration", you don't automatically get that argument; you have to take steps to explicitly provide it.

In Eclipse, you can do this by adding
<code>-Djdk.crypto.KeyAgreement.legacyKDF=true</code> to the VM arguments in the Run Configuration you use to start a module.  If you don't include that argument, you'll get one of the "encryption error" messages identified in PC2 Bugzilla under bug reports [1535](https://pc2.ecs.csus.edu/bugzilla/show_bug.cgi?id=1535), [1420](https://pc2.ecs.csus.edu/bugzilla/show_bug.cgi?id=1420), and
[1443](https://pc2.ecs.csus.edu/bugzilla/show_bug.cgi?id=1443).

For the case of the PC2 <code>build.xml</code> file (the Ant script which builds a PC2 system in Eclipse, and which is also invoked indirectly by <code>package.xml</code> which builds a complete PC2 distribution), since this is an "external tool" (it's invoking Ant external to Eclipse proper), you have to set the VM argument differently.  If you pull down the "Run" menu you'll see "Run Configurations" (those are the Eclipse-internal run configurations) but you'll also see "External Tools > External Tool Configurations".  Selecting that will show you a list of what "external run configurations" you have created; one of them should be something like "build.xml".  (If not, use the little menu icons on the External Tools Configurations dialog to copy and then modify an existing configuration).  Select the "JRE" tab, and enter the <code>-Djdk.crypto.KeyAgreement.legacyKDF=true</code> argument in the "VM arguments" field.

## Using _REST Assured_

[_REST Assured_](https://techbeacon.com/app-dev-testing/how-perform-api-testing-rest-assured) is a Java library that provides a domain-specific language (DSL) for writing tests for RESTful APIs.  Under certain conditions, a SecurityException can be thrown when running a _REST Assured_ unit test in PC&sup2; under Eclipse.
Specifically, an exception may be thrown on a call to method `equalsTo()`.

Solution:  Change the order of the .jars.  Move
the JUnit .jar below the _REST Assured_ and [_Hamcrest_](https://en.wikipedia.org/wiki/Hamcrest) jars in
the classpath.

From .classpath:  
 `<classpathentry kind="lib" path="lib/rest-assured-3.0.3.jar"/> ` 
 `<classpathentry kind="lib" path="lib/hamcrest-library-1.3.jar"/>`  
 `<classpathentry kind="lib" path="lib/hamcrest-core-1.3.jar"/>`  
 `<classpathentry kind="con" path="org.eclipse.jdt.junit.JUNIT_CONTAINER/4"/>`  
 `<classpathentry kind="lib" path="lib/commons-codec-1.9.jar"/>`

Cause: the JUnit jar has Hamcrest methods/package that are used
instead of the the _REST Assured_ and _Hamcrest_ jar.

Details:

 java.lang.SecurityException: class "org.hamcrest.Matchers"'s signer information does not match signer information of other classes in the same package  
   at java.lang.ClassLoader.checkCerts(ClassLoader.java:895)  
   at java.lang.ClassLoader.preDefineClass(ClassLoader.java:665)  
   at java.lang.ClassLoader.defineClass(ClassLoader.java:758)  

Example JUnit code with equalsTo call

For a rest assured equalTo test there may be a 
 given().
  contentType(ContentType.JSON). body(jsonAsMap).
  log().all().
  when().post(loginUrl).
  then().statusCode(200).
  body("contest.name", equalTo("First Contest"));

Solution found here: https://stackoverflow.com/questions/9651784/hamcrest-tests-always-fail
