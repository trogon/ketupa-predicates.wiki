# Examples

### Simple condition example
```c#
var exampleExpression = "{<, 42, 182}";
var engine = new PredicateExpression(exampleExpression);
engine.Prepare();
var result = engine.Evaluate();
```

### Simple conditiona example with variables
```c#
var exampleExpression = "{<, $userId, 182}";
var engine = new PredicateExpression(expression);
engine.Prepare();
var variables = new Dictionary<string, object>();
variables["userId"] = 42;
var result = engine.Evaluate(variables);
```