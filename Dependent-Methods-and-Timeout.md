### Dependent Methods

In case we really need some @Test run before/after another one, we can use the parameter = `dependsOnMethods`.
When we run our test suite, a order will be followed, in the case bellow, the @testMethod2 will be run before @testMethod1, because Method1 depends on Method2.

Remember: The best practice is avoid dependency between tests, they should have low coupling. Running entire for itselves.

```
	@Test(dependsOnMethods= {"testMethod2"})
	public void testMethod1(){
		
	}
	
	@Test
	public void testMethod2(){
		
	}
```

### Timeout

Let's suppose we have a timebox that is acceptable for our test running, thinking about a performance test.
Example unreal scenario: This test has to run in 1 minute, more than this we have to improve our code in order to run faster, if it takes more than 1 minute it has to fail. So to handle it there is a parameter from TNG called "Timeout".

The following example will fail, because the timeout was set as 100 miliseconds, and inside the method there is a thread.sleep which force the @Test wait for 200 miliseconds. So, the test will fail.

```
	@Test(timeOut=100)
	public void testMethod1() throws InterruptedException{
		
	Thread.sleep(200);
	
	}
	
```
