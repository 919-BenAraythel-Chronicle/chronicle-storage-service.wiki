## JUnit Test Suite  
A Tool used to run multiple JUnit Test cases at once.  

## Necessary Code  
```java
package package.name;

import org.junit.runner.RunWith;
import org.junit.runners.Suite;
import org.junit.runners.Suite.SuiteClasses;

@RunWith(Suite.class)
@SuiteClasses({  })
public class ClassName {

}
```

## Creating a JUnit Test Suite in Eclipse:  
Right click the Package you wish to create it in. Then hover over new and select Other. Type in JUnit Test Suite into the filter.  
![Find Object Wizard](https://prnt.sc/zn6921)
Fill in any important details as well as any Test classes you wish to include.  
![Create a JUnit Suite Class](https://prnt.sc/zn6dp5)

You can also add more Test cases into the `@SuiteClasses` Annotation.  
Click Finish.  

