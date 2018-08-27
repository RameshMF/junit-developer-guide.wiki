fail() method belongs to JUnit 4 _org.junit.Asser_t class. In JUnit 5 all JUnit 4 assertion methods are moved to _org.junit.jupiter.api.Assertions_ class.


## void org.junit.Assert.fail(String message)

Fails a test with the given message.
**Parameters:**
* message the identifying message for the AssertionError (null okay)

## Assert.fail(String message) Method Example
Let's create a _largest(final int[] list)_ method to find the largest number in an array. We will write JUnit test for _largest(final int[] list)_ method.
```java
import static org.junit.Assert.assertTrue;
import static org.junit.Assert.fail;

public class AssertFailExample {

	/**
	 * Return the largest element in a list.
	 * 
	 * @param list
	 *            A list of integers
	 * @return The largest number in the given list
	 */
	public int largest(final int[] list) {
		int index, max = Integer.MAX_VALUE;
		for (index = 0; index < list.length - 1; index++) {
			if (list[index] > max) {
				max = list[index];
			}
		}
		return max;
	}
	
	public void testEmpty() {
		try {
			largest(new int[] {});
			fail("Should have thrown an exception");
		} catch (final RuntimeException e) {
			assertTrue(true);
		}
	}	
}
```