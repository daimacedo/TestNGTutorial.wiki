As the invoked method listener, ITestListener has the same purpose, but will run in different time of execution.

See the class:

```
public class Listener_ITestListener implements ITestListener{

	public void onTestStart(ITestResult result) {
		System.out.println("onTestStart: Test Name -> " + result.getMethod().getMethodName());
	}

	public void onTestSuccess(ITestResult result) {
		System.out.println("onTestSucess: Test Name -> " + result.getMethod().getMethodName());
	}

	public void onTestFailure(ITestResult result) {
		System.out.println("onTestFailed: Test Name -> " + result.getMethod().getMethodName());
	}

	public void onTestSkipped(ITestResult result) {
		System.out.println("onTestSkipped: Test Name -> " + result.getMethod().getMethodName());
	}

	public void onTestFailedButWithinSuccessPercentage(ITestResult result) {
		
	}

	public void onStart(ITestContext context) {
		System.out.println("onStart before Tag <test> xml -> " + context.getName());
		ITestNGMethod methods[] = context.getAllTestMethods();
		System.out.println("These methods will be executed in this test tag: " + context.getName());
		for(ITestNGMethod method :methods) {
			System.out.println("Teste: "+ method.getMethodName());
		}
	}

	public void onFinish(ITestContext context) {
		System.out.println("onFinish after Tag <test> xml -> " + context.getName());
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

Following our class Test

```
public class TestNG_ListenersTest {

		@BeforeClass
		public void beforeClass() {
			System.out.println("Running Before Class");
		}

		@AfterClass
		public void afterClass() {
			System.out.println("Running after class");
		}

		@Test
		public void testOne() {
			System.out.println("Running Test One");
		}

		@Test
		public void testTwo() {
			System.out.println("Running Test Two");
			Assert.assertTrue(false);
		}

		@Test(dependsOnMethods = "testTwo")
		public void testThree() {
			System.out.println("Running Test Three");
		}
	}
}
```

XML CONFIG FILE

```
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd" >
<suite name="Listeners TestSuite">
	<listeners>
		<listener class-name="listeners.Listener_ITestListener"></listener>
	</listeners>
	<test name="Application Test 1">
		<classes>
			<class name="testListeners.Test_ITestListener"></class>
		</classes>
	</test>
</suite>
```


The output after running our Suite

```
onStart before Tag <test> xml -> Application Test 1
These methods will be executed in this test tag: Application Test 1
Teste: testTwo
Teste: testThree
Teste: testOne
Running Before Class
onTestStart: Test Name -> testTwo
Running Test Two
onTestFailed: Test Name -> testTwo
onTestStart: Test Name -> testOne
Running Test One
onTestSucess: Test Name -> testOne
onTestSkipped: Test Name -> testThree
onFinish after Tag <test> xml -> Application Test 1
```