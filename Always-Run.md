Always Run is a parameter to set a specific part from code will always run, even something fails, or it is not called in some function.

See the code:

```
	@BeforeMethod(alwaysRun=true)
	public void setUp()
	{
		System.out.println("Before Method running");
	}
	
	@Test(groups = {"bike"}, priority=0)
	public void testNinja()
	{
		System.out.println("Running test -> testHRV");
	}
```

In this case we have one Test and one BeforeMethod, this test belongs to group. In my config.xml I set a group to run, like this:

```
<suite name = "Working with groups">
	<test name = "Test Groups">
		<groups>
			<run>
				<include name="bikes"></include>
			</run>
		</groups>
		<classes>
			<class name= "groups.TestNGGroups"></class>
		</classes>
	</test>
</suite>
```
If BeforeMethod did not have the parameter `"AlwaysRun = true"`, it wont run, because just the methods inside the group "bike" would run, and the BeforeMethods doesn't belong to any group. To fix this, we set the BeforeMethod to always run.

_For before methods (beforeSuite, beforeTest, beforeTestClass and beforeTestMethod, but not beforeGroups)._

_For after methods (afterSuite, afterClass, beforeTestClass and beforeTestMethod): If set to true, this configuration method will be run even if one or more methods invoked previously failed or was skipped._