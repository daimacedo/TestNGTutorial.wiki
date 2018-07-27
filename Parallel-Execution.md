TestNG allows running parallel tests in different ways.

The code bellow shows an example of parallel tests:

```<!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd" >
<suite name="Suite paralela" parallel="tests" thread-count="2">
	<test name = "Teste Paralelo1">
	<parameter name="browser" value="chrome"></parameter>
		<classes>
			<class name = "test.TestLogin"></class>
		</classes>
	</test>
	
	<test name = "Teste Paralelo2">
	<parameter name="browser" value="firefox"></parameter>
		<classes>
			<class name = "test.TestLogin"></class>
		</classes>
	</test>
</suite>
```
The parallelism should be set int the tag <suite>  with the parameter parallel = "<value>".
This <value> can be a:

**_parallel="methods": TestNG will run all your test methods in separate threads. For example, if you have 30 methods, each of them will run in an separated thread, counting 30 threads._**

**_parallel="tests": TestNG will run all the methods in the same <test> tag in the same thread, but each <test> tag will be in a separate thread. (This is the most used)_**

**_parallel="classes": TestNG will run all the methods in the same class in the same thread, but each class will be run in a separate thread._**

Other important parameter is thread-count, it means how many threads will run in parallel, for example, if you have parameterized it in 2 threads, and you have 4 test tags, the tests will starting running 2 tests tags, when one of them finish them the other one will start. (This parameter is really important because should be set according to process power of your server, maybe 10 threads in parallel can break the pipeline)

Is also possible running more than 1 suite in parallel using the command line like this:

`java org.testng.TestNG -suitethreadpoolsize 2 suite1.xml suite2.xml `

