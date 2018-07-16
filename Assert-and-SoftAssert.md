Imports:

`import static org.testng.Assert.assertEquals;`

`import org.testng.Asserts.SoftAssert;`

**Assert:** If you have in the same @Test more than one assert, like assert1, assert2 and assert3, if the assert2 fails, the assert3 won't run. The @Test will fail.

**SoftAssert:** All asserts will run even some of then fails, and if one assert pass, the @Test will pass even more than one asserts fails.

Note: By default if one SoftAssert Pass, the @Test also pass, if you want in case a SoftAssert fails, fail the @Test also (even other SoftAssert in the same @Test pass), you have to use this code:

```
sa.assertAll();

```
