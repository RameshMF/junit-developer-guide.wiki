# Ignoring a Test
If for some reason, you don't want a test to fail, you just want it ignored, you temporarily disable a test.

To ignore a test in JUnit you can either comment a method, or delete the `@Test` annotation; but the test runner will not report such a test. Alternatively, you can add the `@Ignore` annotation in front or after `@Test`. Test runners will report the number of ignored tests, along with the number of tests that ran and the number of tests that failed. 

Note that `@Ignore` takes an optional parameter (a String) if you want to record a reason why a test is being ignored.

```java
package com.developersguide.junit;

import static org.hamcrest.CoreMatchers.is;
import static org.junit.Assert.assertThat;

import org.junit.Ignore;
import org.junit.Test;

public class TestCaseIgnoreTest {

	@Test
	public void test1() {
		assertThat(1 + 1, is(2));
	}
	
	@Ignore
	@Test
	public void test2() {
		assertThat(1 + 2, is(3));
	}

	@Test
	public void test3() {
		assertThat(1 + 3, is(4));
	}

	@Ignore("Test is ignored as a demonstration")
	@Test
	public void test4() {
		assertThat(1 + 4, is(5));
	}

	@Test
	public void test5() {
		assertThat(1 + 5, is(6));
	}

}
```