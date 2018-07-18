In case we really need some @Test run before/after another one, we can use the parameter = `dependsOnMethods`.
When we run our test suite, a order will be followed, in the case bellow, the @testMethod2 will be run before @testMethod1, because Method1 depends on Method2.

Remember: The best practice is avoid dependency between tests, they should have low coupling. Running entire for itselves.

```
	@Test(dependsOnMethods= {"testMethod2"})
	public void testMethod1(){
		
	}
	
	@Test
	public void testMethod2(){
		
	}
```