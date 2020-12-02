## Overview

As described in the _PC2v9 Contest Administrator's Guide_ (available in the **doc** folder in every PC&sup2; download), PC&sup2; can be configured either _interactively_ via the Administrator's _Configure Contest_ screen, or by using [YAML](https://en.wikipedia.org/wiki/YAML) files. Typically, configuration via YAML is done by loading one or more YAML configuration files, which can either be done using the **--load** option when starting the PC&sup2; server or via the **Import Config** tab on the PC&sup2; Admin.  

YAML configuration files are normally stored in a CLICS _Contest Data Package (CDP)_.  A typical CDP includes a folder named `config` containing a YAML file named `contest.yaml` which holds overall contest configuration data.  The CDP `config` folder also contains one subfolder for each contest problem; each contest problem subfolder contains a file named `problem.yaml` containing configuration details for that specific problem.

## YAML File Structure

A YAML file consists of lines containing either colon-separated _key:value_ pairs, or a list of items (called "mappings") starting with a dash. Whitespace (but not allowing tab characters) are used to indicate nested structure. For example, a `contest.yaml` file might contain the following lines:
```yaml
name: ICPC 2022 World Finals
short-name: 2022 Finals
start-time: 2022-06-01T10:00:00Z-08
duration: 5:00:00
scoreboard-freeze-length: 1:00:00
penalty-time: 20
```
This specifies that the name of the contest is "ICPC 2022 World Finals", that an acceptable "short name" for the contest (used for example where display space is limited) is "2022 Finals", that the contest starts on June 1st, 2022 at 10am Pacific Standard Time (GMT-8), that the contest lasts five hours, that the scoreboard will be frozen with one hour remaining in the contest, and that the penalty for an incorrect submission is 20 points (minutes).
