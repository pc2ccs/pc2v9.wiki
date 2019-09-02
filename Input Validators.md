An ''Input Validator'', also called an ''Input Format Validator'', is a program which verifies that the judge's input data file for a specific contest problem is valid.

Because Input Validators are (in most cases) "problem specific", there are no built-in Input Validators in PC2.  However, PC2V9 provides a user interface, both through interactive configuration and via YAML files, which provides support for associating an arbitrary Input Validator program with a specific contest problem.  The Input Validator interface is based on various CLICS Input Format Validator specifications.

=Design Notes=

==Location in CDP==

The validator is under the <tt>input_format_validators</tt> directory,
the validator may be under a sub directory as well.

 config/<problem_short_name>/input_format_validators

 config/a/input_format_validators/ainputval.exe

For other examples see: https://clics.ecs.baylor.edu/index.php/Problem_format#Sample_Directory_.2F_Filenames

==Import Yaml Values==


{|border="1" cellpadding="2"
|+ Table of Variable Substitution
! Name !! Description !! Example
|-
|<code>inputValidatorCommandLine</code>||Command line for input format validator command||{:basename}
|}

Example Yaml
 inputValidatorCommandLine: '{:basename}'

==Variable Substitutions==

When testing input data files, 
These variables are substituted on the Input Validator Command Line.


{|border="1" cellpadding="2"
|+ Table of Variable Substitution
! Name !! Description !! Example
|-
|<code>{:basename}</code>||Name of validator without extension||hello
|-
|<code>{:inputvalidator}</code>||Full name of validator||hello.c
|}


=See Also=
* https://clics.ecs.baylor.edu/index.php/Input_format_validator
* https://clics.ecs.baylor.edu/index.php/Problem_format#Validators
* https://pc2.ecs.csus.edu/wiki/Variable_Substitutions - the entire set of [[Version 9]] executable substitutions
* https://clics.ecs.baylor.edu/index.php/Problem_format#Sample_Directory_.2F_Filenames - sample dir and filenames for CLICS problem in CDP


