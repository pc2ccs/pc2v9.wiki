An _Input Validator_, also called an _Input Format Validator_, is a program which verifies that a judge's input data file for a specific contest problem is valid.

Because Input Validators are (in most cases) "problem specific", there are no built-in Input Validators in PC2v9.  However, PC2V9 provides a user interface, both through interactive configuration and via [[YAML Contest Configuration]] files, which provides support for associating an arbitrary Input Validator program with a specific contest problem.  The Input Validator interface is based on various CLICS Input Format Validator specifications.

## Specifying an Input Validator

An Input Validator program may be loaded into PC2v9 from an arbitrary file location, or as part of a [[Contest Data Package (CDP)]].  When an Input Validator is located within a [[CDP]], it is expected to be under the CDP directory

 `config/\<problem_short_name\>/input_format_validators`
 
 For example, an Input Validator program named _ainputval.exe_ for a problem with short name "a" should be located as

 `config/a/input_format_validators/ainputval.exe`


## Import YAML Values

When specifying an Input Validator via a [[YAML Contest Configuration]] file, the following _substitution variables may be used in the YAML file. When validating input data files, 
these variables are substituted on the Input Validator Command Line.


| Name | Description | Example
| ---- | ----------- | ------- |
|`{:basename}`|Name of validator without extension|hello
|`{:inputvalidator}`|Full name of validator|hello.c



=See Also=
* https://clics.ecs.baylor.edu/index.php/Input_format_validator
* https://clics.ecs.baylor.edu/index.php/Problem_format#Validators
* https://pc2.ecs.csus.edu/wiki/Variable_Substitutions - the entire set of [[Version 9]] executable substitutions
* https://clics.ecs.baylor.edu/index.php/Problem_format#Sample_Directory_.2F_Filenames - sample dir and filenames for CLICS problem in CDP


