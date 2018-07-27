An example of usage of ITestResult it catch the status of a run test.

```
	@AfterMethod
	public void afterMethod(ITestResult result){
		System.out.println("teste");
		if(result.getStatus()==ITestResult.FAILURE) {
			System.out.println("Failed: " + result.getMethod().getMethodName());
			
		}
		if(result.getStatus()==ITestResult.SUCCESS) {
			System.out.println("Sucessful: " + result.getMethod().getMethodName());
		}
	}
```
It can be used to manage the result of tests. I take actions based on that. In this case, after each method, the afterMethod will verify the status of the test and make an action on that. I can for example, take a screenshot if the test fails.

JavaDoc

http://static.javadoc.io/org.testng/testng/6.8.21/org/testng/ITestResult.html