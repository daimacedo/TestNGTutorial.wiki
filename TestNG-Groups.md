Groups is a parameter used within @Test tag to group tests in reasonable series which makes sense running together.

One test can belongs to more than one groups, but in case to run both groups which a test belongs, the test will run twice.

Example of config file grouping tests.

```
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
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
In the case above, only the @Tests containing the group = "bikes" will be run. All others, won't be.

If you have a class, with many tests, and all of them belong a group (example, group = "cars"), and in this same class you have tag @Before/@After, this @Before/@After won't run too. Because just the Tests checked with the group "cars" will run. A way to force @Before/@After run, even a group is set, is marking the tag @Before with attribute "AlwaysRun=True" (inside the java class).

Example:
```
	@BeforeMethod(alwaysRun=true)
	public void setUp()
	{
		System.out.println("Before Method running");
	}
```