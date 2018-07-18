In case we don't want to run a test, there are 2 ways to ignore it.

First one is the annotation @Ignore and the 2nd one is by adding a parameter `(enabled=false)`.

Examples:

```
	@Ignore
	@Test(dependsOnMethods= {"testMethod2"}, timeOut=100)
	public void testMethod1() throws InterruptedException{
		
		System.out.println("Running TestMethod1");
		Thread.sleep(200);
	
	}
	
	@Test(enabled=false)
	public void testMethod2(){
		System.out.println("Running TestMethod2");
		
	}
```