## Overview
In this guide, we will learn how to execute tests in order. By default, JUnit executes tests in any order.

The source code for this example is available on [GitHub](https://github.com/RameshMF/junit-developer-guide/tree/master/junit-test-execution-order).
 
## Test execution order

By design, _JUnit_ does not specify the execution order of test method invocations. Until now, the methods were simply invoked in the order returned by the reflection API. However, using the JVM order is unwise since the Java platform does not specify any particular order, and in fact JDK 7 returns a more or less random order. Of course, well-written test code would not assume any order, but some do, and a predictable failure is better than a random failure on certain platforms.

From version 4.11, JUnit will by default use a deterministic, but not predictable, order `(MethodSorters.DEFAULT)`. To change the test execution order simply annotate your test class using `@FixMethodOrder` and specify one of the available MethodSorters:

`@FixMethodOrder(MethodSorters.JVM)`: Leaves the test methods in the order returned by the JVM. This order may vary from run to run.

`@FixMethodOrder(MethodSorters.NAME_ASCENDING)`: Sorts the test methods by method name, in lexicographic order.

## Example
```java
package com.developersguide.junit;

import org.junit.FixMethodOrder;

import org.junit.Test;
import org.junit.runners.MethodSorters;

@FixMethodOrder(MethodSorters.NAME_ASCENDING)
public class TestMethodOrder {

    @Test
    public void testA() {
        System.out.println("first");
    }
    @Test
    public void testB() {
        System.out.println("second");
    }
    @Test
    public void testC() {
        System.out.println("third");
    }
    
    @Test
    public void testE() {
        System.out.println("fifth");
    }
    
    @Test
    public void testD() {
        System.out.println("fourth");
    }
}
```
Above code will execute the test methods in the order of their names, sorted in ascending order.

## Conclusion
In this guide, we learned how to execute tests in order. By default, JUnit executes tests in any order.
The source code for this example is available on [GitHub](https://github.com/RameshMF/junit-developer-guide/tree/master/junit-test-execution-order).
diagram here