## Welcome to the ketupa predicates wiki!

### Syntax
* `{` - Predicate opening
* `}` - Predicate closing
* `,` - Argument separator
* `$data` - External variable

### Available predicates
* `=` - equals, two arguments are equal
* `NOT` - inverts logical value, changes True to False, and False to True
* `OR` - combines two predicate, where one of two predicates has to be True
* `AND` - combines two predicate, where both predicates has to be True

### Examples
* `{=, 31, 41}` - Number 31 is equals to number 41
* `{=, $data, 41}` - Value of $data is equals to number 41
* `{AND, {=, $data, 42}, {=,$user,11}}` - Value of $data is equals to number 41

### Notes
The variable parsing is not available at the moment, you can use string replace to insert values into predicate expression.