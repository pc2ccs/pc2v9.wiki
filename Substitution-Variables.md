There are a number of places in PC2 which support the notion of "Substitution Variables".  These are variables that are defined as "templates" during configuration, and are replaced (substituted) with specific values at runtime.  Substitution variables consist of a name (string) preceded by a open curly brace and colon and followed by a closing curly brace; for example:  `{:language}`.  For this example, in any configuration item which supports variable substitution, the appearance of `{:language}` would be replaced by the identifier of the currently-specified programming language.

The following table lists the substitution variables supported by PC2.  Note that not all substitution variables are supported in all configuration locations; for example, `{:teamname}` will be substituted with the current team's name in configuration elements related to scoreboard displays, but `{:teamname}` is meaningless when configuring an Output Validator (and hence would just be treated as a literal string).

Table of recognized substitution variables.




