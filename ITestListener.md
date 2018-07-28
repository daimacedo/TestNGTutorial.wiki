As the invoked method listener, ITestListener has the same purpose, but will run in different time of execution.

See the class:

```
public class TestNG_ITestListener implements ITestListener{

	public void onTestStart(ITestResult result) {

	}

	public void onTestSuccess(ITestResult result) {

		
	}

	public void onTestFailure(ITestResult result) {
		
	}

	public void onTestSkipped(ITestResult result) {
		
	}

	public void onTestFailedButWithinSuccessPercentage(ITestResult result) {
		
	}

	public void onStart(ITestContext context) {
		
	}

	public void onFinish(ITestContext context) {
		
	}

}
```
These are the methods contained in the ITestListener and need to be override in our definition.

Explaining when each method will run:

onTestStart: Will run Before each @Test start running.

onTestSuccess: Will run After successful test.

onTestFailure:  Will run After a failed test.

onTestSkipped:  Will run After skipped test.

onStart: Will run before the tag <test> on the testNG.xml file config start running (Before the test methods start running)

onFinish: Will run after the tag <test> on the testNG.xml file config start running (After the test methods have finished)