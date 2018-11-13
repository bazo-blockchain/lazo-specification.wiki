Order of Precedence Proposal:
```
expression
  : expression ('++' | '--'),
  | newExpression,
  | indexAccess,
  | memberAccess,
  | call,
  | '(' expression ')',
  | ('!' | '~' | '++' | '--' | '+' | '-') expression,
  | castExpression,
  | expression '**' expression,
  | expression ('*' | '/' | '%') expression,
  | expression ('+' | '-') expression,
  | expression ('<<' | '>>') expression,
  | expression ('<' | '>' | '<=' | '>=') expression,
  | expression ('==' | '!=') expression,
  | expression '&' expression,
  | expression '^' expression,
  | expression '|' expression,
  | expression '&&' expression,
  | expression '||' expression,
  | expression '?' expression ':' expression,
  | expression ('=' | '|=' | '^=' | '&=' | '<<=' | '>>=' | '+=' | '-=' | '*=' | '/=' | '%=' | '**=' ) expression,
  | expression ',' expression,
  | primaryExpression;

primaryExpression 
    : INTEGER,
    | CHARACTER,
    | STRING,
    | BOOL,
    | IDENTIFIER;

indexAccess
  : expression '[' expression? ']';

memberAccess
  : expression '.' IDENTIFIER;

newExpression
  : 'new' typeCreation;

typeCreation
  : structCreation,
  | arrayCreation,
  | mapCreation;
```