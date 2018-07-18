In the test class is possible to set an order to run our @Tests

(It is not a good practice because in a big suit will be hard to maintain a priority. All tests should have a unique priority to run).

Furthermore, our tests should be independent to avoid fails one tests in case a dependent one broken.

In the class, @tests will seem like that:

```
	@Test(groups= {"cars", "sedan"}, priority=1)
	public void testAudiA6()
	{
		System.out.println("Running test -> testAudiA6");
	}
	@Test(groups = {"cars", "SUV"}, priority=0)
	public void testHRV()
	{
		System.out.println("Running test -> testHRV");
	}
	
```