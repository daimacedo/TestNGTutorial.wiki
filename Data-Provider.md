Note: Data Provider is one way of setting parameters, so it is NOT possible to use @DataProvider and @Parameters together, they have the same purpose but are implemented distinct. 

Provider is a kind of DataSet, where each group of key:values will be run once, at the same test.

Example of DataProvider:

```
package test;
public class DataProvider {
	
//needed to insert the @tag
	@DataProvider(name="inputs")
	public Object[][] getData() {
		return new Object[][] {{"Citroen","c3"},{"VW","Jetta"},{"Honda","Civic"}};
	}
}

```

The method getData, will return an object with 3 "json", and each json will set in our test once.
We also have to give a name to the dataProvider (Preferentially) one that makes sense.

So, in the @Test, this DataProvider should be set, following:

```
package test;
import org.testng.annotations.Test;

public class TestDataProvider {

	@Test(dataProvider="inputs", dataProviderClass=DataProvider.class)
	public void testDataProvider(String one, String two) {
		System.out.println("Testando: " + one + " " + two);
	}
}

```

This test will run 3 times, because in our DataProvider we have 3 groups of datas.

```
{{"Citroen","c3"},
  {"VW","Jetta"},
  {"Honda","Civic"}};
```

In our tag @Test we have to call our dataProvider, passing the name of dataProvider we will use. And if the data provider is in a different class, we need to provide the class name, where the DataProvider is. Like this:
`@Test(dataProvider="inputs", dataProviderClass=DataProvider.class)`

Other important point is, we have to pass the values by parameters, in our DataProvider.class we have defined an object with 2 positions `Object[][] getData` and this positions received 3 groups of 2 strings which one `{{"Citroen","c3"},{"VW","Jetta"},{"Honda","Civic"}};` .

So in the @Test we have to define 2 String to receive the 2 values of each group of data. (It has to be the exactly number of parameters coming from DataProvider we are using.)

A DataProvider can be defined into a class test our outside (in another class). To improve the organization, the better way is creating a class to organize the DataProviders, and it can be divided in more than one class of providers.
