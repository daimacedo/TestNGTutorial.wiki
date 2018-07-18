**@BeforeSuite: ** The annotated method will be run before all tests in this suite.

**@AfterSuite: **The annotated method will be run after all tests in this suite.

**@BeforeTest: **Inside the config.xml has a tag <test>, the @BeforeTest will run before the tests start running, right after @BeforeSuite
 
**@AfterTest: **Inside the config.xml has a tag <test>, the @AfterTest will run after the tests start running, right before @BeforeSuite

**@BeforeClass: **The annotated method will be run before the first test method in the current class is invoked. 

**@AfterClass: **The annotated method will be run after all the test methods in the current class have been run. 

**@BeforeMethod: **The annotated method will be run before each test method inside the class.

**@AfterMethod: **The annotated method will be run after each test method inside the class.