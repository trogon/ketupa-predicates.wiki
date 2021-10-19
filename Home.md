## Welcome to the ketupa predicates wiki!

### Syntax
* `{` - Predicate opening
* `}` - Predicate closing
* `,` - Argument separator
* `$data` - External variable

### Available predicates:
* `=` - equals, two arguments are equal

### Examples:
* `{=, 31, 41}` - Number 31 is equals to number 41
* `{=, $data, 41}` - Value of $data is equals to number 41

### Notes:
The variable parsing is not available at the moment, you can use string replace to insert values into predicate expression.