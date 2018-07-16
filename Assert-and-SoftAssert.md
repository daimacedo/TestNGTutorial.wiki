Imports:

`import static org.testng.Assert.assertEquals;`

`import org.testng.Asserts.SoftAssert;`

Assert: If you have in the same @Test more than one assert, like assert1, assert2 and assert3, if the assert2 fails, the assert3 won't run. The @Test will fail.

SoftAssert: All asserts will run even some of then fails, and if one assert pass, the @Test will pass even more than one asserts fails.

