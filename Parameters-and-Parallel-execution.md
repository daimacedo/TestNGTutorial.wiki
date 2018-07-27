TestNG can handle parameters from the xml file.
Parameters should be define after the tag <suite>

Something like this:

```
<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd" >
<suite name = "Test Parameters">
<parameter name="browser" value="chrome"></parameter>
<parameter name="SO" value="linux"></parameter>
<parameter name="response" value="201,202,203"></parameter>
	<test name = "Test Parameters">
		<classes>
			<class name="testclasses.TestNG_TestParameters"></class>
		</classes>
	</test>
</suite>
```

In our code, a tag should be defined to set a parameter, this tag is @Parameter, above the @Test/@Before, etc annotation and receive the exactly name given on xml file.
A variable should be set into the method as a parameters to receive the "value" contained into tav <parameter> in xml file.

`	@Parameters({"response"})`
	`@Test`
	`public void test1(String _response) {`
		
		`String[] stringArray = _response.split(",");`
		`System.out.println("test1");`
		`for(int i=0; i<stringArray.length;i++) {`
			`System.out.println("Parameter response from xml file: " + stringArray[i]);`
		`}`
	`}`


