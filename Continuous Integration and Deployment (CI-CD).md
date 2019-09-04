The open-source version of PC2V9 is housed at [**GitHub**](https://github.com) in the
[**PC2V9 repository**](https://github.com/pc2ccs/pc2v9)
under the [**pc2ccs organization**](https://github.com/pc2ccs). 
When any change is checked into the PC2V9 repo (whether on the master branch or any other branch)
a new "build" of the system is automatically generated.  However, the build process currently does not take place on GitHub.

Instead, there is an equivalent [pc2ccs project](https://gitlab.com/pc2ccs) on [GitLab](https://gitlab.com).
The GitLab project constantly monitors the PC2V9 project on GitHub, and whenever a change is committed it pulls a copy of the updated GitHub repo to GitLab and then invokes a [GitLab Continuous Integration/Deployment pipeline](https://docs.gitlab.com/ee/ci/) (CI/CD) to perform a build. 

The PC2V9 GitLab CI/CD pipeline is controlled by a configuration file named `.gitlab-ci.yml`; this file is part of the PC2V9 repository (on both GitHub and GitLab). The file contains [GitLab YAML instructions](https://docs.gitlab.com/ee/ci/yaml/) which direct the building of the system from source, run a series of JUnit tests, package the resulting files into a "PC2 Distribution", and copy the distribution to the [PC2 TUG page](https://pc2.ecs.csus.edu/pc2tug.join.html) on the [main PC2 website](https://pc2.ecs.csus.edu/).  Each new build/distribution can be accessed/downloaded from the [GitLab Builds](https://pc2.ecs.csus.edu/pc2tug/builds/gitlab/v9.allgitlabbuilds.php) link on the PC2 TUG page.

The copying of the completed distribution to the PC2 webpage on the ECS machine is accomplished as follows.  

* Initially, an "access token" was generated under the PC2CCS group on GitLab, following the instructions given at [this GitLab page](https://gitlab.com/profile/personal_access_tokens) (requires GitLab PC2CCS login credentials to access).  The access token was then copied to the [GitLab PC2CCS settings](https://gitlab.com/pc2ccs/pc2v9/-/settings/ci_cd), under _Variables_ using the name **AUTHKEY**.  

* When the GitLab `gitlab-ci.yaml` script completes a PC2 Build, the "job-deploy" stage in the script fetches the AUTHKEY access token value from the settings, determines the URL to the completed build artifacts, and uses `curl` to invoke a script on `pc2.ecs.csus.edu` named `grabgitlabartifacts.cgi`.  This script, which is stored in the `cgi-bin` folder on the ECS machine, (aka 
[https://pc2.ecs.csus.edu/cgi-bin/grabgitlabartifacts.cgi](https://pc2.ecs.csus.edu/cgi-bin/grabgitlabartifacts.cgi) )
uses the provided access token and URL to fetch the build artifacts from GitLab, copy them to a new "build page" housed in a folder named as the build number under the [ECS GitLab Builds page](https://pc2.ecs.csus.edu/pc2tug/builds/gitlab/), and also adds a new entry pointing to the new build page onto the [ECS GitLab Builds page](https://pc2.ecs.csus.edu/pc2tug/builds/gitlab/v9.allgitlabbuilds.php).


Note that each new build is housed in a folder named for the build number (e.g., Build 5183 will be housed in [https://pc2.ecs.csus.edu/pc2tug/builds/gitlab/5183](https://pc2.ecs.csus.edu/pc2tug/builds/gitlab/5183)).  However, the information displayed on the [GitLab Builds page](https://pc2.ecs.csus.edu/pc2tug/builds/gitlab/v9.allgitlabbuilds.php) will include additional information if the build was done on some branch _**other than the master branch**_.  Specifically, for every build which occurs on a branch which is _not_ the master branch, the links to the build artifacts will include a tilde (~) character followed by (a representation of) the name of the branch itself.  Specifically, the branch name "representation" following the tilde will be the GitLab `CI_COMMIT_REF_SLUG`, a "URL-friendly" representation of the full branch name.  

As an example, if Build 5183 was generated as a result of a commit made on a branch named "issue-9", then the name of the downloadable zip file for the build will be `pc2-9.7build-5183~issue-9.zip`. Branches with more complex names may be altered as defined by the specification for GitLab `CI_COMMIT_REF_SLUG` values (see [this GitLab page](https://docs.gitlab.com/ee/ci/variables/predefined_variables.html) for details).