Invoke Methods Listener is a listener which will always run before and after each invocation in the class.

Example: Lets suppose we have an class Test with a @BeforeMethod, two @Test and a @AfterMethod... The code inside the class where the listener was implemented will run before and after method, not even a @Test, it will happen in all methods declared.

```
public class Listener1 implements IInvokedMethodListener{
	public void beforeInvocation(IInvokedMethod arg0, ITestResult arg1) {
		System.out.println("Running before Invoke");
	}
	
	public void afterInvocation(IInvokedMethod arg0, ITestResult arg1) {
		System.out.println("Running after Invoke");
	}
	
}
```
Here the listener is defined.

The method beforeInvocation will be invoked before any call in any method where the listener be called.

The method afterInvocation will be invoked after any call in any method where the listener be called.


```
@Listeners(Listener1.class)
public class TestNG_ListenersTest {
	
	@BeforeClass
	public void beforeClass(){
		System.out.println("Running Before Class");
	}
	
	@AfterClass
	public void afterClass() {
		System.out.println("Running after class");
	}
	
	@Test
	public void testOne()
	{
		System.out.println("Running Test One");
	}

	@Test
	public void testTwo()
	{
		System.out.println("Running Test Two");
	}
}
```
To call our listener inside a class this tag is necessary `@Listeners(Listener1.class)` - Where Listener1 is the name of the class where we implemented our listener.

After execute the test the output to this suite will be like this:

```
Running before Invoke
Running Before Class
Running after Invoke
Running before Invoke
Running Test One
Running after Invoke
Running before Invoke
Running Test Two
Running after Invoke
PASSED: testOne
PASSED: testTwo
```
