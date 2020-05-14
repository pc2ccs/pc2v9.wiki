## Overview
The open-source version of PC2v9 is housed at [**GitHub**](https://github.com) in the
[**pc2v9 repository**](https://github.com/pc2ccs/pc2v9)
under the [**pc2ccs organization**](https://github.com/pc2ccs). 
When any change is merged into the PC2v9 repo (whether on the _master_ branch or the _develop_ branch)
a new "build" of the system is automatically generated.  However, the build process does not take place on GitHub.

Instead, there is an equivalent [pc2ccs project](https://gitlab.com/pc2ccs) on [GitLab](https://gitlab.com).
The GitLab project constantly monitors the PC2v9 project on GitHub, and whenever a change is committed it pulls a copy of the updated GitHub repo to GitLab and then invokes a [GitLab Continuous Integration/Deployment](https://docs.gitlab.com/ee/ci/) (CI/CD) [pipeline](https://docs.gitlab.com/ee/ci/pipelines/) to perform a build. 

The PC2v9 GitLab CI/CD pipeline is controlled by a configuration file named `.gitlab-ci.yml`; this file is part of the PC2v9 repository (on both GitHub and GitLab). The file contains [GitLab YAML instructions](https://docs.gitlab.com/ee/ci/yaml/) which build the system from source, run a series of JUnit tests, package the resulting files into a "PC&sup2; Distribution", and copy the distribution to the appropriate repository within the PC2CCS project on GitHub.  

Builds resulting from changes to the _master_ branch are called _releases_, and are inserted into the **pc2ccs/builds** repository on GitHub; builds resulting from changes to the _develop_ branch are called _nightly builds_ and are inserted into the **pc2ccs/nightly-builds** repository (also on GitHub).  As a backup, every build is also copied to the [older PC&sup2; website](https://pc2.ecs.csus.edu/) maintained in the [College of Engineering & Computer Science](https://www.csus.edu/college/engineering-computer-science/) infrastructure at [CSUS](https://www.csus.edu/).  

The PC&sup2; GitLab pipeline also invokes a tool called [Hugo](https://gohugo.io/) to generate a new version of the [PC&sup2; GitHub website](https://pc2ccs.github.io/) containing updated references to the newly-built distribution; see the separate wiki article on [[Building the PC2 GitHub Website]] for details.

## CI/CD Details

As described above, the CI/CD process for building and deploying a PC&sup2; distribution to the PC&sup2; webpages runs in a [GitLab _**pipeline**_](https://docs.gitlab.com/ee/ci/pipelines/) driven by the commands (YAML statements) in the `.gitlab-ci.yml` file. This file defines the process as being split into multiple [GitLab pipeline _**jobs**_](https://docs.gitlab.com/ee/ci/pipelines/) run in three sequential _**stages**_:  the _**build**_ stage, the _**deploy**_ stage, and the _**update website**_ stage.[1]  These stages and their jobs run on a GitLab Ubuntu Linux platform which includes openjdk-8, Hugo, [Ant](https://ant.apache.org/), [curl](https://curl.haxx.se/), [jq](https://stedolan.github.io/jq/), and [httpie](https://httpie.org/).

Initially, several "access tokens" were generated under the PC2CCS group on GitLab, following the instructions given at [this GitLab page](https://gitlab.com/profile/personal_access_tokens) (note that accessing the PC2CCS GitLab page to generate/manipulate things such as access tokens requires GitLab PC2CCS login credentials).  The access tokens were then saved as _Variables_ under the [GitLab PC2CCS settings](https://gitlab.com/pc2ccs/pc2v9/-/settings/ci_cd). Access tokens saved ahead of time in this manner include **AUTHKEY**, used to access the PC&sup2; ECS repository; **GITHUB_TOKEN**, used during HTTP accesses to the GitHub PC&sup2; repository; and **SSH_PRIVATE_KEY**, used during `git clone` operations which clone PC&sup2; GitHub repositories onto the GitLab machine.

### Build Stage

The **build** stage runs in a single GitLab "job" named "**job-build**".  This job runs a script which does the following:
* Runs [_**Ant**_](https://ant.apache.org/) on the PC&sup2; `package.xml` file. This command does the following things:
  * Compiles all the PC&sup2; project source (including the source for sub-projects such as the [Web Team Interface(WTI)](https://github.com/pc2ccs/pc2v9/wiki/Web-Team-Interface-Implementation)).
  * Runs all the project-defined [JUnits](https://junit.org/junit4/).
  * Creates a set of _distribution artifacts_ (**.zip**, **.jar**, **.gz**, and **.txt** files) in a folder named **dist**.
* Writes a job-specific ID (called *CI_JOB_ID*) to the **dist** folder (for use in the subsequent _deploy_ stage jobs).

### Deploy Stage
The **deploy** stage comprises three separate _jobs_, each of which runs independently (that is, in parallel with the others).  The **deploy** stage jobs run only after the **build** stage has completed.  The three jobs in the **deploy** stage are named:

* **push release to GitHub**
* **push nightly to GitHub**
* **push to ECS at CSUS**

Each of these jobs is described below.  


#### Job: Push Release to GitHub

This job starts with a [GitLab pipeline YAML **_rule_**](https://docs.gitlab.com/ee/ci/yaml/#rules) that checks whether 
the Git commit that triggered this build was a commit on the GitHub _**master**_ branch.  If not, the rule terminates the job (in other words, this job only continues for commits to the **master** branch -- that is, for changes which result in creating a new "pre-release/release-candidate").

If the job continues, it next executes a series commands as follows:
* Insure that the PC&sup2; private SSH key for accessing GitHub is contained in the **.ssh** folder on the GitLab machine.
* Use the program `ssh-keyscan` to fetch the _github.com_ SSH public key and store it in the local **known_hosts** file.
* Set values for the **user.name** and **user.email** global Git parameters.  The **user.name** value is **PC2 bot**.  Currently, the **user.email** address is _pc2@troyspaws.com_; this is planned to change to _pc2@pc2.ccs.icpc.global_ if/when approval for that domain is obtained. [2]
* Use [sed](https://www.gnu.org/software/sed/manual/sed.html) to construct a PC&sup2; VERSION number out of the just-built distribution.
* Use Git to clone the **pc2ccs/builds** repo from GitHub onto the local machine.
* Add a new release item to the local **builds** repo, then push it back to the GitHub **builds** repo.
* Use [`httpie`](https://httpie.org/) (a tool for doing command-line HTTP operations) to execute an HTTP POST via the [GitHub API](https://developer.github.com/v3/). This posts a new _release_, tagged with the PC&sup2; version number, in the **/releases** folder of the PC&sup2; GitHub **builds** repo. The posted release is marked as a _prerelease_ (release candidate).
* Execute a "for loop" which uses `httpie` to copy (POST) each **.zip**, **.tar.gz**, and (if it exists) **sha256.txt** and **sha512.txt** file to the **/assets** folder under the **/releases** folder for the current release on the PC&sup2; **builds** repo.   [`jq`](https://stedolan.github.io/jq/) (a tool for command-line JSON processing, similar to [sed](https://www.gnu.org/software/sed/manual/sed.html)) is used to generate the JSON form of the uploaded data.

This completes the upload of the release artifacts to GitHub.

#### Job: Push Nightly to GitHub

This job is nearly identical to the [Push Release to GitHub job](https://github.com/pc2ccs/pc2v9/wiki/Continuous-Integration-and-Deployment-%28CI-CD%29/_edit#job-push-release-to-github).  The _differences_ are as follows:

* This job starts with a rule which checks whether the current build was committed to the **develop** branch (instead of the **master** branch).  If not, the job terminates.
* Whereas the **Push Release** job clones the GitHub **builds** repo (into which it pushes the tagged release and its artifacts), this job clones and uses the **nightly-builds** GitHub repo.
* This job uses a slightly different form for the tag which it assigns to the distribution which it pushes to the GitHub repo. (The job uses precisely the same `sed` command to build the VERSION string as that used in the **Push Release to Github** job, but this job then uses that VERSION string to generate a different variable **TAG_NAME** for the distribution.)
*  Whereas the **Push Release** job uses the pattern ***.tar.gz** when selecting artifacts to upload, this job uses the pattern ***.gz**.  (The difference thus being that the **Push Release** job will only upload **tar** gzipped files while this job will upload _all_ gzipped files.  It's not clear whether there's a good reason for this or not.)

In all other respects the **Push Nightly to GitHub** job is identical to the **Push Release to GitHub** job.

#### Job: Push to ECS at CSUS

The purpose of this job (as mentioned above) is to push a backup copy of the newly-built PC&sup2; distribution to the ECS infrastructure at CSUS.  It performs the following tasks:
* Uses the [sed](https://www.gnu.org/software/sed/manual/sed.html) stream editor to examine the .zip file contained in the just-built distribution in the **/dist** folder, and from that creates a variable _BUILDNUMBER_ holding the currently PC&sup2; build number.
* Constructs a variable *BUILD_JOB_ID* holding the GitLab job id saved during the build stage.
* Uses _curl_ to invoke a script named `grabgitlabartifacts.cgi` residing on the PC&sup2; ECS machine, passing to the script the AUTHKEY and the URL back to the GitLab location containing the artifacts for the specified BUILDNUMBER and BUILD_JOB_ID.

At this point the **Push to ECS at CSUS** job finishes.  However, the operations which it has triggered continue. 

Specifically, the `grabgitlabartifacts.cgi` script, which is stored in the `cgi-bin` folder on the ECS machine (at
[https://pc2.ecs.csus.edu/cgi-bin/grabgitlabartifacts.cgi](https://pc2.ecs.csus.edu/cgi-bin/grabgitlabartifacts.cgi)) 
uses the provided access token and URL to fetch the build artifacts from GitLab, copy them to a new "build page" housed in a folder named as the build number under the [ECS GitLab Builds page](https://pc2.ecs.csus.edu/pc2tug/builds/gitlab/), and also adds a new entry pointing to the new build page onto the [ECS GitLab Builds page](https://pc2.ecs.csus.edu/pc2tug/builds/gitlab/v9.allgitlabbuilds.php), completing the backup.

Note that each new build is housed in a folder named for the build number (e.g., Build 5183 will be housed in [https://pc2.ecs.csus.edu/pc2tug/builds/gitlab/5183](https://pc2.ecs.csus.edu/pc2tug/builds/gitlab/5183)).  However, the information displayed on the [GitLab Builds page](https://pc2.ecs.csus.edu/pc2tug/builds/gitlab/v9.allgitlabbuilds.php) will include additional information if the build was done on some branch _**other than the master branch**_.  Specifically, for every build which occurs on a branch which is _not_ the master branch, the links to the build artifacts will include a tilde (~) character followed by (a representation of) the name of the branch itself.  Specifically, the branch name "representation" following the tilde will be the GitLab `CI_COMMIT_REF_SLUG`, a "URL-friendly" representation of the full branch name.  

As an example, if Build 5183 was generated as a result of a commit made on a branch named "issue-9", then the name of the downloadable zip file for the build will be `pc2-9.7build-5183~issue-9.zip`. Branches with more complex names may be altered as defined by the specification for GitLab `CI_COMMIT_REF_SLUG` values (see [this GitLab page](https://docs.gitlab.com/ee/ci/variables/predefined_variables.html) for details).


### Update Website Stage

Once all the jobs in the **deploy** stage have completed, the GitLab pipeline runs a stage named **website** (a clearer name might be **update-website**, since that's what happens in this stage).  The **website** stage contains a single _job_, whose name actually _is_ **update website**.  

Like the **deploy** stage jobs, the **update website** job starts by checking to see what branch the commit which generated the current build occurred on.  If the branch was either **develop** OR **master**, the job continues; otherwise it terminates without doing anything else.

The next part of **update website** operates analogously to the **deploy** jobs described above:  it updates the SSH key store (with a private key allowing access to the [PC&sup2; github.io website](https://pc2ccs.github.io/)) along with updating the Git **user.name** and **user.email** values.  After that, **update website** does the following things:

* Execute a Python script named `populate-releases` which populates the JSON files used by Hugo with information on the currently available releases.
* Clones the [PC&sup2; GitHub.io website repository](https://github.com/pc2ccs/pc2ccs.github.io) onto the local machine in a folder named **website**.
* Changes to the **website/public** folder and runs Hugo in that folder.  Hugo reads the contents of the folder and uses the template information therein to update the (local) website contents.
* Runs **sed** to fix references to "&" in various HTML files in the local website files.
* Commits all the changed website files to the (local) git repository and then pushes the changes back to the pc2ccs/github.io repository.

The effect of this job is to update all of the files defining the PC&sup2; github.io web site; refreshing any web page in that site will cause it to display links to the newly-created distribution.



---------
[1] _Stages_ in a GitLab CI/CD pipeline run _serially_ (that is, one after the other); the `.gitlab-ci.yml` file specifies the order in which stages are to be executed.  _Jobs_ within a given _stage_ can (and typically do) run in _parallel_, on separate virtual machines designed for that purpose.

[2] As of this writing (May 2020), the domain **pc2.ccs.icpc.global** has yet to be created...