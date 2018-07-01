In this post, we will learn all the Assert statements available in _JUnit 4_.

The assertions are available for all _primitive types, Objects, and arrays (either of primitives or Objects)_.

The parameters order, within the assertion, is the expected value followed by the actual value; optionally the first parameter can be a String message that represents the message output of the evaluated condition.

There’s only one slightly different in how is defined the assertThat assertions, but we’ll cover it later on.

List of Assert statements available in JUnit 4.
```java
import static org.junit.Assert.assertArrayEquals;
import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertFalse;
import static org.junit.Assert.assertNotNull;
import static org.junit.Assert.assertNotSame;
import static org.junit.Assert.assertNull;
import static org.junit.Assert.assertSame;
import static org.junit.Assert.assertThat;
import static org.junit.Assert.assertTrue;
```
Let's discuss each asserts with an example.

Let’s start with the assertEquals one.

## assertEquals
The assertEquals assertion verifies that the expected and the actual values are equal:
```java
@Test
public void whenAssertingEquality_thenEqual() {
    String expected = "Baeldung";
    String actual = "Baeldung";
 
    assertEquals(expected, actual);
}
```
It’s also possible to specify a message to display when the assertion fails:

```java
assertEquals("failure - strings are not equal", expected, actual);
```
## assertArrayEquals
If we want to assert that two arrays are equals, we can use the assertArrayEquals:
```java
@Test
public void whenAssertingArraysEquality_thenEqual() {
    char[] expected = {'J','u','n','i','t'};
    char[] actual = "Junit".toCharArray();
     
    assertArrayEquals(expected, actual);
}
```
If both arrays are null, the assertion will consider them equal:
```java
@Test
public void givenNullArrays_whenAssertingArraysEquality_thenEqual() {
    int[] expected = null;
    int[] actual = null;
 
    assertArrayEquals(expected, actual);
}
```
## assertNotNull and assertNull
When we want to test if an object is null we can use the assertNull assertion:
```java
@Test
public void whenAssertingNull_thenTrue() {
    Object car = null;
     
    assertNull("The car should be null", car);
}
```
In the opposite way, if we want to assert that an object should not be null we can use the assertNotNull assertion.

## assertNotSame and assertSame
With assertNotSame, it’s possible to verify if two variables don’t refer to the same object:

```java
@Test
public void whenAssertingNotSameObject_thenDifferent() {
    Object cat = new Object();
    Object dog = new Object();
 
    assertNotSame(cat, dog);
}
```
Otherwise, when we want to verify that two variables refer to the same object, we can use the assertSame assertion.

## assertTrue and assertFalse
In case we want to verify that a certain condition is true or false, we can respectively use the assertTrue assertion or the assertFalse one:

```java
@Test
public void whenAssertingConditions_thenVerified() {
    assertTrue("5 is greater then 4", 5 > 4);
    assertFalse("5 is not greater then 6", 5 > 6);
}
```
## fail
The fail assertion fails a test throwing an AssertionFailedError. It can be used to verify that an actual exception is thrown or when we want to make a test failing during its development.

Let’s see how we can use it in the first scenario:

```java
@Test
public void whenCheckingExceptionMessage_thenEqual() {
    try {
        methodThatShouldThrowException();
        fail("Exception not thrown");
    } catch (UnsupportedOperationException e) {
        assertEquals("Operation Not Supported", e.getMessage());
    }
}
```
## assertThat
The assertThat assertion is the only one in JUnit 4 that has a reverse order of the parameters compared to the other assertions.

In this case, the assertion has an optional failure message, the actual value, and a Matcher object.

Let’s see how we can use this assertion to check if an array contains particular values:

```java
@Test
public void testAssertThatHasItems() {
    assertThat(
      Arrays.asList("Java", "Kotlin", "Scala"), 
      hasItems("Java", "Kotlin"));
}
```
Additional information, on the powerful use of the assertThat assertion with Matcher object, is available at Testing with **Hamcrest**.