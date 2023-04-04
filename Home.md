### Typo found in 17.4.1.8 query
```
SELECT ?aLabel1 ?bLabel
```
should be
```
SELECT ?aLabel ?bLabel
```

### Rule 116
```
[116] AdditiveExpression ::= MultiplicativeExpression ( '+' MultiplicativeExpression | '-' MultiplicativeExpression | ( NumericLiteralPositive | NumericLiteralNegative ) ( ( '*' UnaryExpression ) | ( '/' UnaryExpression ) )* )*
```
The following part is not captured in the current parser.　In practice, there seems to be no problem.
```
( NumericLiteralPositive | NumericLiteralNegative ) ( ( '*' UnaryExpression ) | ( '/' UnaryExpression ) )*
```

# Repository maintenance
* `$ n.run webpack`
* `$ n.version.patch`
* Edit `index.html` using the commit hash
* Edit `README.md` using the version number