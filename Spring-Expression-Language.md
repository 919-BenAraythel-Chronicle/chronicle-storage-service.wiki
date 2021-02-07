Spring Expression Language (SpEL) is an expression language associated with Spring for querying and manipulating a graph at runtime.

It can be used in both XML or annotation-based Spring configurations.
Spring Expressions begin with a # symbols:
\n
`#{${someProperty} + 16}`

## Arithmetic Operators:
* \+
* \-
* \*
* ^
* / (div)
* % (mod)

## Relational Operators:
* \< (lt)   Less Than
* \> (gt)   Greater Than
* == (eq)  Equals
* != (ne)  Not Equals
* <= (le)  Less Than or Equal to
* >= (ge)  Greater Than or Equal to

Note*: In XML configuration, you cannot user < and > symbols from relational operators.

## Logical Operators:
* && (and)
* || (or)
* ! (not)

## Conditional Operators:
* ?:

## Regex Operators:
* matches

## Annotation Example:
```java
@Value("#{1 != 1}") // returns false
private boolean notEqual;
```

```java
@Value("#{1 ne 1}") // returns false
private boolean notEquals;
```

```java
@Value("#{'100' matches '\\d+' }") // returns true
private boolean validStringResult;
```

## XML Example:
```xml
<bean id="spelOperators" class="com.baeldung.spring.spel.SpelOperators">
   <property name="equal" value="#{1 == 1}"/>
   <property name="notEqual" value="#{1 lt 1}"/>
   <property name="greaterThanOrEqual" value="#{someCar.engine.numberOfCylinders >= 6}"/>
   <property name="and" value="#{someCar.horsePower == 250 and someCar.engine.capacity lt 4000}"/>
   <property name="or" value="#{someCar.horsePower > 300 or someCar.engine.capacity > 3000}"/>
   <property name="addString" value="#{someCar.model + ' manufactured by ' + someCar.make}"/>
</bean>
```

References: https://www.baeldung.com/spring-expression-language