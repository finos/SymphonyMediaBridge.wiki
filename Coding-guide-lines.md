# Decoration
* Use camel case always.
* Class / type names start with capital letter
* Prefer constants in capital and snake case. MAX_INT
* Use _ before private member variables
* Omit _ prefix for public member variables, especially in passive structs as most code will use these directly and it improves readability of that code

# Naming
* Avoid abbreviations
* Use as short names as possible but convey as much meaning as possible and be specific
* Avoid generic meaningless names like DataInfo

# Structure
* Let clang format the code according to format file
* Break down code blocks into well named smaller methods that will tell the reader what the code does
* Break down complex conditions and store in temporary bool variables that convey meaning and tells reader what is being decided or calculated
* Avoid automatic type conversions and declare single parameter constructors as explicit
* Use auto when possible for local variables if it reduces use of long type names or templates

