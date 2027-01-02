# Simple - Built-in Operators

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

[Back to Simple Language](simple-language.md)

## Built-in Operators

The simple language has limited support for operators that are used in predicates to evaluate whether a condition is either _true_ or _false_.

Camel operators require the left value must be enclosed in `${ }`. The syntax is:

```text
${leftValue} OP rightValue
```

Where the `rightValue` can be a string literal enclosed in `' '`, `null`, a constant value or another expression enclosed in `${ }`.

> **Important**
> There **must** be spaces around the operator.

Camel will automatically type convert the rightValue type to the leftValue type, so it is able to e.g., convert a string into a numeric, so you can use `>` comparison for numeric values.

### Where the operators go

An operator can be written inside `${ }` or outside it:

```text
${body != null && body.size() > 0}     (1)
${body} != null && ${body.size()} > 0  (2)
```

<table><tbody><tr><td><i class="conum" data-value="1"></i><b>1</b></td><td>the braces hold a predicate, and answer whether it matches</td></tr><tr><td><i class="conum" data-value="2"></i><b>2</b></td><td>the operators are between the functions, and the whole text is the predicate</td></tr></tbody></table>

Both mean the same thing. Inside the braces the answer is a value, so it can be used in a template as well: `Over three: ${header.n > 3}` gives `Over three: true`.

An operator is only an operator when whitespace surrounds it, which is what keeps a name such as `${header.Content-Length}` and a pattern such as `${date:now:yyyy-MM-dd}` a plain function.

### Comparison Operators

The following comparison operators are supported:

 
| Operator | Description |
| --- | --- |
| `==` | equals |
| `>` | greater than |
| `>=` | greater than or equals |
| `<` | less than |
| `<=` | less than or equals |
| `!=` | not equals |
| `=~` | For testing if the regular expression on the right-hand side matches a part of the left-hand side, as `=~` does in Groovy, Perl, Ruby and Bash: `$\{header.country} =~ 'DK|SE'`. The right-hand side is a quoted literal, which is the regular expression as written (a `$\{...}` in it is text, not a function), or a function such as `$\{header.pattern}`. A quoted literal is checked when the route starts. |
| `!=~` | For testing if the regular expression on the right-hand side matches no part of the left-hand side. Also written as `!~`, as in Perl and Ruby. |
| `==~` | For testing if the regular expression on the right-hand side matches the whole left-hand side, as in Groovy. The same as `regex`. |
| `equalsIgnoreCase` | equals, ignoring case when comparing String values |
| `!equalsIgnoreCase` | not equals, ignoring case when comparing String values |
| `contains` | For testing if contains in a string-based value |
| `!contains` | For testing if it does not contain in a string-based value |
| `containsIgnoreCase` | For testing if contains by ignoring case sensitivity in a string-based value |
| `!containsIgnoreCase` | For testing if it does not contain by ignoring case sensitivity in a string-based value |
| `endsWith` | For testing if the left-hand side string ends with the right-hand string. |
| `!endsWith` | For testing if the left-hand side string does not end with the right-hand string. |
| `equals` | For testing if the left-hand side string is equal to the right-hand string, compared as text only. |
| `!equals` | For testing if the left-hand side string is not equal to the right-hand string, compared as text only. |
| `in` | For matching if in a set of values: a list in parentheses, as in Python and SQL, such as `('gold', 'silver')`, or in brackets, as in Groovy and Python, such as `['gold', 'silver']`, or a text with the values separated by comma, such as `'gold, silver'`. The values of a list are separated by commas, and numbers may be negative, such as `(-1, 0)`. In a text, the spaces after a comma are not part of a value, and any other space is. If you want to include an empty value in the text, then it must be defined using double comma, e.g. `",,bronze,silver,gold"`, which is a set of four values with an empty value and then the three medals. |
| `!in` | For matching if not in a set of values, written as for `in`. Also written as `not in`, as in Python and SQL. |
| `is` | For matching if the left-hand side type is an instance of the value, or with `is null` if it is null. |
| `!is` | For matching if the left-hand side type is not an instance of the value, or with `!is null` if it is not null. |
| `range` | For matching if the left-hand side is within a range of values defined as numbers: `from..to`. |
| `!range` | For matching if the left-hand side is not within a range of values defined as numbers: `from..to`. |
| `regex` | For matching against a given regular expression pattern defined as a String value. The whole value must match, as with Java’s `String.matches`; `=~` matches a part of it. |
| `!regex` | For not matching against a given regular expression pattern defined as a String value |
| `startsWith` | For testing if the left-hand side string starts with the right-hand string. |
| `!startsWith` | For testing if the left-hand side string does not start with the right-hand string. |
> **Note**
> Before Camel 4.25, `=~` and `!=~` compared for equals ignoring case, which is now `equalsIgnoreCase` and `!equalsIgnoreCase`, and `containsIgnoreCase` was written `~~`, which still works but is deprecated.

When both sides of `==` are strings made up only of digits, they are compared as numbers. That is what makes `0001 == 001` true, which is usually what you want for values that happen to be written with padding, such as the hour from `${date:now:HH}`. It is not what you want for identifiers like account numbers, where the leading zeros carry meaning. Use `equals` for those, as it always compares the two values as text:

```java
// Account1 is "0001" and Account2 is "001"
.filter().simple("${header.Account1} == ${header.Account2}")     // true, compared as numbers
.filter().simple("${header.Account1} equals ${header.Account2}") // false, compared as text
```

### Numeric Operators

The following numeric operators can be used:

 
| Operator | Description |
| --- | --- |
| `++` | To increment a number by one. The left-hand side must be a function, otherwise parsed as literal. |
| `--` | To decrement a number by one. The left-hand side must be a function, otherwise parsed as literal. |

These operators are unary and requires to be attached directly next to a function:

```text
${function}OP
```

For example to increment the result of the function:

```java
simple("${header.myNumber}++ > 10");
```

And the same for decrement:

```java
simple("${header.myNumber}-- < 10");
```

Simple has no arithmetic operators (`+ - * / %`). To add a number use the `sum` function, and to subtract use it with a negative number:

```java
simple("${sum(${header.myNumber},5)} > 10");
simple("${sum(${header.myNumber},-5)} < 10");
```

For any other calculation use another language, such as a `groovy` expression, or a bean.

Arithmetic inside the braces, such as `${header.myNumber + 5}` or `${header.myNumber * 2}`, fails with an error that says what to write. A header, variable or exchange property that has such a name is read with brackets: `${header[a + 1]}`. A minus, slash or percent sign without spaces is part of the name, so `${header.item-1}` and `${header.a/2}` read a header of that name. A word that is not a function is part of the name too, as in `${header.a + b}`.

> **Note**
> In an expression, the text outside a function is plain text: `${header.myNumber} + 5` gives the text `10 + 5` when the header is `10`. This is also the case for a value of the `iif` function, and for a value of the ternary operator that starts with `${`.

### Other Operators

The following other operators can be used:

 
| Operator | Description |
| --- | --- |
| `? :` | The ternary operator evaluates a condition and returns a value based on the result. If the condition is true, the first value (after `?`) is returned; otherwise, the second value (after `:`) is returned. There must be spaces around both `?` and `:` operators. This is similar to the ternary operator in Java. |
| `?:` | The elvis operator returns the left-hand side if it has an effective Boolean value of true, otherwise it returns the right-hand side. This is useful for providing fallback values when an expression may evaluate to a value with an effective Boolean value of false (such as `null`, `false`, `0`, empty/blank string). |
| `~>` | The chain operator is used in the situations where multiple nested functions need to be applied to a value, while making it easy to read. The value on the left-hand-side is evaluated, and set as the new message body before evaluating the right-hand-side function. This concept is similar to the [Pipeline EIP](../eips/pipeline-eip.md). |
| `?~>` | The null-safe chain operator, where the chain will not continue when a function returned `null`. |
| `:=` | Assigns a local variable in the init block at the top of an expression (`$init{ $minAge := 18; }init$`), see [Init Blocks](simple-advanced.md#_init_blocks). |
| `~:=` | Declares a local custom function in the init block, usually as a chain (`$init{ $clean ~:= ${trim()} ~> ${uppercase()}; }init$`), called as `${clean()}`, see [Init Blocks with custom functions](simple-advanced.md#_init_blocks_with_custom_functions). |

#### Ternary Operator

The syntax for the ternary operator is:

```text
${leftValue OP rightValue ? trueValue : falseValue}
```

The condition may be several comparisons joined by `&&` or `||`:

```text
${header.age > 18 && header.country == 'DK' ? 'yes' : 'no'}
```

The whole ternary must be inside a single `${ }`. Outside `${ }` a Simple expression is a template, so a `?` and a `:` there are literal text and the operator is not evaluated. For example:

```text
${body.size()} == 0 ? ${null} : ${body[0]}
```

is not a ternary: it returns the text `1 == 0 ? : ...`, because only the two functions are evaluated and the rest is copied as-is.

For example the following ternary operator will return `positive` if header `foo` is greater than 0, otherwise `negative`:

```java
simple("${header.foo > 0 ? 'positive' : 'negative'}");
```

The two values can be a quoted literal, a number, `true`, `false`, `null`, or a nested function:

```java
simple("${header.foo > 0 ? 1 : 0}");
simple("${header.foo > 0 ? ${header.foo} : null}");
```

Ternary operators can also be nested to handle multiple conditions:

```java
simple("${header.score >= 90 ? 'A' : ${header.score >= 80 ? 'B' : 'C'}}");
```

#### Elvis Operator

For example the following elvis operator will return the username header unless its null or empty, which then the default value of `Guest` is returned.

```java
simple("${header.username} ?: 'Guest'");
```

From Camel 4.24 the elvis operator can also be written inside the braces, where it means the same: `$\{a ?: b}` is `${a} ?: b`.

```java
simple("${header.username ?: 'Guest'}");
simple("Hello ${header.nickname ?: ${header.username} ?: 'Guest'}");
```

The same values fall back (null, an empty value, `false` and `0`), and the fallback is a quoted literal, a number, `true`, `false`, `null` or a function, as after the braces.

The form after the braces stays the one to use in general, as it also works before Camel 4.24. The form inside the braces is the one to use where a single `${...}` is read, such as a [SQL](../../4.22.x/sql-component.md) parameter `:#${...}`, which reads up to the first `}`. In a query read from a file (`sql:classpath:query.sql`) that is:

```sql
select * from orders limit :#${header.limit ?: 10}
```

The endpoint URI itself cannot hold it, as a `?` there starts the options of the endpoint.

Like the other operators, `?:` is the operator only with a space on both sides: `${header.limit ?:10}` reads a header named `limit ?:10`, and in `${header.limit} ?:10` the `?:10` is text after the header.

#### Chain Operator

The syntax for the chain operator is:

```text
${leftValue} ~> ${rightValue}
```

And there can be as many chains:

```text
${leftValue} ~> ${midValue} ~> ${midValue} ~> ${rightValue}
```

For example if the message body contains `Hello World` then the follow would return `WORLD`:

```java
simple("${substringAfter('Hello')} ~> ${trim()} ~> ${uppercase()}");
```

The _null safe_ variant (`?~>`) can be used to avoid `NullPointerException` if it’s accepted to not continue the chain when any function returned `null`:

However, many of the simple functions have NPE protection built-in, so this variant is only needed in special situations.

#### Using $param as input parameter value

> **Important**
> The chain operator will by default pass results via the message body. This usually works well with most functions. However, when you need to be in full control then use `$param` as the magic parameter which represents the passed value from the previous function in the chain.

Suppose the message body contains `" Hello World from the Camel "` then the following chain works out of the box:

```java
simple("${trim()} ~> ${replace('Hello','Hi')} ~> ${split(' ')} ~> ${size()}");
```

And here is the same example where we explicit use `$param` in the parameters where we need the input to be:

```java
simple("${trim()} ~> ${replace('Hello','Hi',$param)} ~> ${split($param,' ')} ~> ${size($param)}");
```

### Boolean Operators

And the following boolean operators can be used to group expressions:

 
| Operator | Description |
| --- | --- |
| `&&` | The `and` operator is used to group two expressions if both operands evaluates to `true`. |
| `||` | The `or` operator is used to group two expressions if any operand evaluates to `true`. |
| `!` | The `not` operator negates the function, or the group in parentheses, that follows it, answering the opposite of what that function answers as a predicate. |

`&&` binds tighter than `||`, as in Java, JavaScript and SQL, and parentheses group a part of a predicate:

```java
// a || (b && c): true for a gold customer, and for a silver customer in DK
simple("${header.level} == 'gold' || ${header.level} == 'silver' && ${header.country} == 'DK'")

// parentheses decide the order: a gold or silver customer, in DK
simple("(${header.level} == 'gold' || ${header.level} == 'silver') && ${header.country} == 'DK'")

// ! negates a group
simple("${body} != null && !(${header.country} == 'DK' || ${header.country} == 'SE')")
```

The same works in a predicate written inside one `${ }`, and in the condition of a ternary:

```java
simple("${(header.level == 'gold' || header.level == 'silver') && header.country == 'DK'}")
simple("${!(header.country == 'DK' || header.country == 'SE')}")
simple("${(header.level == 'gold' || header.level == 'silver') && header.country == 'DK' ? 'yes' : 'no'}")
```

A `(` starts a group where a predicate may start, and a `)` ends it where a predicate may end, so a parenthesis in a literal or a function, such as `'(x)'` or `$\{body.substring(1)}`, is unaffected. Whitespace next to a parenthesis may be a space, a tab or a line break, so a predicate can be split over lines, as is common in XML and YAML routes.

> **Note**
> Before Camel 4.25, `&&` and `||` were evaluated from left to right, so `a || b && c` was `(a || b) && c`, and parentheses were not supported.

`and`, `or` and `not` are the words for `&&`, `||` and `!`, as Python and SQL write them, in lower case and with a space around them:

```java
simple("${header.country} in ('DK', 'SE') and not ${header.blocked}")
simple("not (${header.level} == 'gold' or ${header.level} == 'silver')")
```

The `!` operator is written directly in front of the function it negates, and only in a predicate:

```java
// true when the body is not empty
simple("!${body.isEmpty()}")

// the same written inside the braces
simple("${!body.isEmpty()}")

// it groups with && and || like any other predicate, and negates only its own function
simple("!${body.isEmpty()} && ${header.foo} == 'bar'")
simple("${!body.isEmpty() && header.foo == 'bar'}")
```

In an expression a `!` is ordinary text, so a message such as `Hello ${body}!` is unaffected.

`!` answers the opposite of what the function answers as a predicate on its own, which is the rule the language already uses: a value that is not null and not `false` is true, and null is false.

  
| Expression | Answer | Why |
| --- | --- | --- |
| `!$\{body.isEmpty()}` | `true` | the body is not empty |
| `!$\{header.missing}` | `true` | a missing header is false, so its opposite is true |
| `!${body}` | `false` | a body that is set is true |

#### Where it does not work

-   **A `!` must be directly in front of the function.** `! $\{body.isEmpty()}` with a space is not the operator.
    
-   **`!` negates a function or a group, not a comparison.** `!${body} == 'x'` is refused: write `!(${body} == 'x')`, or negate the operator instead and write `${body} != 'x'`, or one of `!contains`, `!startsWith`, `!endsWith`, `!in`, `!is`, `!range`, `!regex`, which are unchanged.
    
-   **It cannot be the right hand side of a comparison.** `${body} == !$\{header.foo}` is refused.
    
-   **Double negation only works inside the braces.** `$\{!!body.isEmpty()}` answers what you would expect, while `!!$\{body.isEmpty()}` is not valid.
    

The syntax for AND is:

```text
${leftValue} OP rightValue && ${leftValue} OP rightValue
```

And the syntax for OR is:

```text
${leftValue} OP rightValue || ${leftValue} OP rightValue
```

Some examples:

```java
// exact equals match
simple("${header.foo} == 'foo'")

// ignore case when comparing, so if the header has value FOO, this will match
simple("${header.foo} equalsIgnoreCase 'foo'")

// a regular expression that matches a part of the value, as in Groovy and Perl
simple("${header.country} =~ 'DK|SE'")

// here Camel will type convert '100' into the type of header.bar and if it is an Integer '100' will also be converter to an Integer
simple("${header.bar} == '100'")

simple("${header.bar} == 100")

// 100 will be converter to the type of header.bar, so we can do > comparison
simple("${header.bar} > 100")

// if the value of header.bar was 100, value returned will be 101. header.bar itself will not be changed.
simple("${header.bar}++")
```

### Using Operators with different Java Object types

When you compare with different types such as String and int, then you have to take a bit of care. Camel will use the type from the left-hand side as first priority. And fallback to the right-hand side type if both values couldn’t be compared based on that type. This means you can flip the values to enforce a specific type. Suppose the bar value above is a String.

Then you can flip the equation:

```java
simple("100 < ${header.bar}")
```

which then ensures the int type is used as first priority.

This may change in the future if the Camel team improves the binary comparison operations to prefer numeric types to String-based. It’s most often the String type which causes problems when comparing with numbers.

```java
// testing for null
simple("${header.baz} == null")

// testing for not null
simple("${header.baz} != null")
```

And a bit more advanced example where the right value is another expression

```java
simple("${header.date} == ${date:now:yyyyMMdd}")

simple("${header.type} == ${bean:orderService?method=getOrderType}")
```

And an example with `contains`, testing if the title contains the word Camel

```java
simple("${header.title} contains 'Camel'")
```

And an example with regex, testing if the number header is a 4-digit value:

```java
simple("${header.number} regex '\\d{4}'")
```

And finally an example if the header equals any of the values in the list, written in parentheses as in Python and SQL, in brackets as in Groovy and Python, or as a text with the values separated by comma (the spaces after a comma are not part of a value). As in those languages, text values in a list are quoted: `('gold', 'silver')`, not `(gold, silver)`, and the values are separated by commas: `(1 2)` is an error, not a list. This also works for numbers etc., as Camel will convert each element into the type of the left-hand side. When the left-hand side is a number, each element is compared by its numeric value, so an `Integer` header with value `2` is not in `'2.5,3.5'`, and it is in `'2.0,3.0'`.

```java
simple("${header.type} in ('gold', 'silver')")
simple("${header.type} in ['gold', 'silver']")
simple("${header.type} in 'gold, silver'")
simple("${header.number} in (1, 2, 3)")
```

And for all the last 3, we also support the negate test using not:

```java
simple("${header.type} !in ('gold', 'silver')")
simple("${header.type} not in ('gold', 'silver')")
```

And you can test if the type is a certain instance, e.g., for instance a String

```java
simple("${header.type} is 'java.lang.String'")
```

Some types can be written with their short name:

```java
simple("${header.type} is 'String'")
simple("${body} is 'List'")
```

The short names that work are:

-   `String`, and the wrappers of the primitive types, such as `Integer` and `Boolean` (a primitive type such as `int` never matches, as a value is always an object)
    
-   the types of `java.util`, such as `List`, `Map`, `Set` and `Collection` (since Camel 4.25)
    
-   arrays of the types above and of the primitive types, such as `String[]`, `List[]` and `byte[]`, and `Object[]`
    
-   `JsonObject` and `JsonArray` of `camel-util-json`, and `Json` for the `Jsonable` interface that both implement
    

Any other type needs its fully qualified class name, such as `java.lang.Number`.

The short names of the `java.util` types work with the `is` operator only. A function that takes a type, such as `${bodyAs(type)}`, `${headerAs(key,type)}` or `${type:name}`, needs the fully qualified class name, such as `java.util.List`.

> **Note**
> A JSON text in the message body is a `String` (or a stream), not a `List` or a `Map`. Unmarshal it first, for example with `unmarshal().json()`, before `${body} is 'List'` can match.

Ranges are also supported. The range interval requires numbers and both from and end are inclusive. For instance, to test whether a value is between 100 and 199:

```java
simple("${header.number} range 100..199")
```

Notice we use `..` in the range without spaces. It is based on the same syntax as Groovy.

```java
simple("${header.number} range '100..199'")
```

As the XML DSL does not have all the power as the Java DSL with all its various builder methods, you have to resort to using some other languages for testing with simple operators. Now you can do this with the simple language. In the sample below, we want to test it if the header is a widget order:

_XML-only:_

```xml
<route>
  <from uri="seda:orders"/>
  <filter>
    <simple>${header.type} == 'widget'</simple>
    <to uri="bean:orderService?method=handleWidget"/>
  </filter>
</route>
```

### Combining multiple expression using AND / OR Operator

If you have two expressions you can combine them with the `&&` (and) or `||` (or) operator.

For instance:

```java
simple("${header.title} contains 'Camel' && ${header.type} == 'gold'")
```

And of course the `||` is also supported. The sample would be:

```java
simple("${header.title} contains 'Camel' || ${header.type} == 'gold'")
```

### Writing operators in XML

In XML, `<` and `&` are special characters, so a Simple predicate in an XML route must escape them. Write `<` as `&lt;`, `<=` as `&lt;=` and `&&` as `&amp;&amp;`:

```xml
<filter>
  <simple>${header.amount} &lt; 100 &amp;&amp; ${header.country} == 'DK'</simple>
  <to uri="direct:small"/>
</filter>
```

Or wrap the whole predicate in a CDATA section, which keeps it as you would write it in Java:

```xml
<filter>
  <simple><![CDATA[${header.amount} < 100 && ${header.country} == 'DK']]></simple>
  <to uri="direct:small"/>
</filter>
```

The `and` and `or` words avoid `&amp;&amp;`, but `<` and `<=` still need `&lt;` or CDATA:

```xml
<filter>
  <simple>${header.amount} &lt; 100 and ${header.country} == 'DK'</simple>
  <to uri="direct:small"/>
</filter>
```

`>`, `>=` and `||` need no escaping.