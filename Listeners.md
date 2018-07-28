Listeners are an interface, which have some behaviors to be executed when an specific triggers is triggered.

TestNG help us with some of them, the mains ones are:

_IInvokedMethodListener_
_ITestListener_
_ISuiteListener_

To use a listener, is necessary create a class, containing a override of methods from the listener in use.
It also required to set in our Test Class or in our xml file (config) set what class listener are we using.