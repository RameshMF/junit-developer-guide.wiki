This post gives an overview of _JUnit Framework_.
## 1. What is JUnit?
JUnit is a simple, open source framework to write and run repeatable tests. It is an instance of the xUnit architecture for unit testing frameworks. JUnit features include:

* Assertions for testing expected results
* Test fixtures for sharing common test data
* Test runners for running tests
JUnit was originally written by _Erich Gamma and Kent Beck_.

## 2. Benefits of using JUnit
1. _JUnit_ is a testing framework that developers use for writing test cases while developing the software. They would write and run test cases for every function they write. So using this, you make sure that every single line of code will be tested.

2. Every time you make a small or a big modification in the code (in any function), you can make sure that the function is performing well and has not broken any older functionality by executing all JUnit test cases in one go written for that function. So, you write a test case once, and go on using the test case, again and again, to make sure that- everytime software is modified it is working as expected!

3. Using JUnit, you can easily create and most importantly manage a rich unit test case suite for the entire software.

4. Any new member in the team can easily understand the test cases written and managed using JUnit and consequently contribute towards writing more test cases for developing a robust software.

5. _JUnit _has become a standard for testing in Java programming language and is supported by almost all IDE’s e.g Netbeans, Eclipse etc. So, you work in any standardized IDE environment, you would find the support of JUnit in it. If you are using an IDE for developing Java software, you can create and manage test cases with the help of JUnit wizards which would further enhance your productivity. You can execute a test case or a group of test cases by clicking on some options in the IDE and check the reports instantly using a different color combination.

6. You can also integrate Ant with JUnit to allow executing test suites (all unit test cases) as part of the build process, capturing their output, and generating rich color enhanced reports. So, every time your build is ready, you can check the JUnit report which would instantly tell the complete unit testing status.

## 3. JUnit Simple Basic Template
The following templates are a good starting point. Copy/paste and edit these templates to suit your coding style.

SampleTest is a basic test template:
```java
import static org.junit.Assert.*;
 
public class SampleTest {
 
    private java.util.List emptyList;
 
    /**
     * Sets up the test fixture. 
     * (Called before every test case method.)
     */
    @Before
    public void setUp() {
        emptyList = new java.util.ArrayList();
    }
 
    /**
     * Tears down the test fixture. 
     * (Called after every test case method.)
     */
    @After
    public void tearDown() {
        emptyList = null;
    }
    
    @Test
    public void testSomeBehavior() {
        assertEquals("Empty list should have 0 elements", 0, emptyList.size());
    }
 
    @Test(expected=IndexOutOfBoundsException.class)
    public void testForException() {
        Object o = emptyList.get(0);
    }
}
```
## 4. Fixture

let's see how to The _setUp()_ and _tearDown()_ code once for all of my tests.
If two or more tests must share the same test fixture state, then the tests may be trying to tell you that the classes under test have some undesirable dependencies.

Refactoring the design to further decouple the classes under test and eliminate code duplication is usually a better investment than setting up a shared test fixture.

You can add a @BeforeClass annotation to a method to be run before all the tests in a class, and a @AfterClass annotation to a method to be run after all the tests in a class. Here's an example:

```java
import org.junit.*;
import static org.junit.Assert.*;
import java.util.*;
 
public class SimpleTest {
 
    private Collection collection;
    
    @BeforeClass
    public static void oneTimeSetUp() {
        // one-time initialization code        
    }
 
    @AfterClass
    public static void oneTimeTearDown() {
        // one-time cleanup code
    }
 
    @Before
    public void setUp() {
        collection = new ArrayList();
    }
    
    @After
    public void tearDown() {
        collection.clear();
    }
 
    @Test
    public void testEmptyCollection() {
        assertTrue(collection.isEmpty());
    }
    
    @Test
    public void testOneItemCollection() {
        collection.add("itemA");
        assertEquals(1, collection.size());
    }
}
```
Given this test, the methods will execute in the following order:
```java
oneTimeSetUp()
setUp()
testEmptyCollection()
tearDown()
setUp()
testOneItemCollection()
tearDown()
oneTimeTearDown()
```
### 4.1 Fixture Example
* Add a field for each part of the fixture
* Annotate a method with _@org.junit.Before_ and initialize the variables in that method
* Annotate a method with _@org.junit.After_ to release any permanent resources you allocated in setUp
For example, to write several test cases that want to work with different combinations of 12 Swiss Francs, 14 Swiss Francs, and 28 US Dollars, first create a fixture:
```java
public class MoneyTest {
    private Money f12CHF;
    private Money f14CHF;
    private Money f28USD;

    @Before public void setUp() {
        f12CHF= new Money(12, "CHF");
        f14CHF= new Money(14, "CHF");
        f28USD= new Money(28, "USD");
    }
}
```
Once you have the Fixture in place, you can write as many Test Cases as you’d like. Add as many test methods (annotated with @Test) as you’d like.

## 5. Create Simple JUnit Test Case

1. Annotate a method with _@org.junit.Test_

2. When you want to check a value, import org.junit.Assert.* statically, call assertTrue() and pass a boolean that is true if the test succeeds

3. Run test

For example, to test that the sum of two Moneys with the same currency contains a value which is the sum of the values of the two Moneys, write:
```java
@Test
public void simpleAdd() {
    Money m12CHF= new Money(12, "CHF");
    Money m14CHF= new Money(14, "CHF");
    Money expected= new Money(26, "CHF");
    Money result= m12CHF.add(m14CHF);
    assertTrue(expected.equals(result));
}
```
If you want to write a test similar to one you have already written, write a Fixture instead.

## 6. Expected Exceptions
How do you verify that code throws exceptions as expected?

Verifying that code completes normally is only part of programming. Making sure the code behaves as expected in exceptional situations is part of the craft of programming too. For example:
```java
new ArrayList<Object>().get(0);
```
This code should throw an _IndexOutOfBoundsException_. The _@Test_ annotation has an optional parameter expected that takes as values subclasses of _Throwable_. If we wanted to verify that _ArrayList_ throws the correct exception, we would write:
```java
@Test(expected= IndexOutOfBoundsException.class)
public void empty() {
    new ArrayList<Object>().get(0);
}
```
## 7. Conclusion
In this post, we have discussed what is JUnit framework and benefits of using JUnit Framework, basic template, fixture and an example. Learn JUnit framework on [JUnit 4 Developers Guide](http://java-developers-guide.blogspot.com/p/junit-4.html).


