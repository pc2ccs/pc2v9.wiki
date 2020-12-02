## Overview

As described in the _PC2v9 Contest Administrator's Guide_ (available in the **doc** folder in every PC&sup2; download), PC&sup2; can be configured either _interactively_ via the Administrator's _Configure Contest_ screen, or by using [YAML](https://en.wikipedia.org/wiki/YAML) files. Typically, configuration via YAML is done by loading one or more YAML configuration files, which can either be done using the **--load** option when starting the PC&sup2; server or via the **Import Config** tab on the PC&sup2; Admin.  

YAML configuration files are normally stored in a CLICS _Contest Data Package (CDP)_.  A typical CDP includes a folder named `config` containing a YAML file named `contest.yaml` which holds overall contest configuration data.  The CDP `config` folder also contains one subfolder for each contest problem; each contest problem subfolder contains a file named `problem.yaml` containing configuration details for that specific problem.

## YAML Configuration File Structure

