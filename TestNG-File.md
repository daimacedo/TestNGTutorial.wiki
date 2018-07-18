A testng config file <nomefile>.xml should be created to execute tests.

More than one testng file could be created in order to set different suit/test in which one.

Exemple from config.xml

```
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd" >
<suite name="Teste Suite">
	<test name="Teste">
		<classes>
			<class name="testclasses.TestNGAssert"></class>
			<class name="testclasses.TestNGSoftAssert"></class>
		</classes>
	</test>
</suite>
```
_****Important information:****_

_****The tag <test> requires a name. An error will occurs if we don't name the tag `<test>`****_

_****The tag <classes> is required on file.xml config. Even we have a group to run, it is necessary set all classes from test we want to run.****_