Entire test classes or individual test methods may be disabled via the @Disabled annotation, via one of the annotations discussed in Conditional Test Execution, or via a custom ExecutionCondition.
Here’s a `@Disabled` test class.
```java
import org.junit.jupiter.api.Disabled;
import org.junit.jupiter.api.Test;

@Disabled
class DisabledClassDemo {
    @Test
    void testWillBeSkipped() {
    }
}
```
And here’s a test class that contains a `@Disabled` test method.
```java
import org.junit.jupiter.api.Disabled;
import org.junit.jupiter.api.Test;

class DisabledTestsDemo {

    @Disabled
    @Test
    void testWillBeSkipped() {
    }

    @Test
    void testWillBeExecuted() {
    }
}
```

## More Examples
```java
package com.javadevelopersguide.junit5;

import org.junit.jupiter.api.Disabled;
import org.junit.jupiter.api.Test;

@Disabled
class DisabledClassDemo {
    @Test
    void testWillBeSkipped() {
    	System.out.println("testWillBeSkipped");
    }
    
    @Test
    void testWillBeExecuted() {
    	System.out.println("testWillBeExecuted");
    }
    
    @Test
    void test1() {
    	System.out.println("test 1");
    }
    
    @Test
    void test2() {
    	System.out.println("test 2");
    }
    
    @Test
    void test3() {
    	System.out.println("test 2");
    }
}
```