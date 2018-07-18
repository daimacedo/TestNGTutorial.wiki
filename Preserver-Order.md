We can preserver the running order by adding a parameter on out config.xml like this:

```
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd" >
<suite name="Teste Suite">
	<test name="Teste" preserve-order="true">
		<classes>
			<class name="testclasses.TestNGAssert"></class>
			<class name="testclasses.TestNGSoftAssert"></class>
			<class name="dependentMethods.DependentMethods"></class>
		</classes>
	</test>
</suite>
```
_Then, the test classes will run the classes in order (but not the tests inside the classes)._