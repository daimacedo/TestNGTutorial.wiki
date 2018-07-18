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