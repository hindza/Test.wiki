``` groovy
//This part adds the "Invalid HTTP Status Codes" type Assertion in the targetied the named Test Step.
//Status codes can be added or removed as it suits your needs.
testRunner.testCase.testSteps["FA1-F1-STAR-STAR"]
.addAssertion("Invalid HTTP Status Codes")
.setCodes("400,401,402,403,404,500")

//This part adds the "Valid HTTP Status Codes" type Assertion in the targetied the named Test Step.
//Status codes can be added or removed as it suits your needs.
testRunner.testCase.testSteps["FA1-F1-STAR-STAR"]
.addAssertion("Valid HTTP Status Codes")
.setCodes("200")

//This part takes the Response string from the targeted Test Step and displays it onscreen.
//Then it adds a "Contains" type Assertion and inserts the string (from the previous step) into the targeted Test Step.
def VariableA = testRunner.testCase.getTestStepByName('Test Step Name').testRequest.response.contentAsString
log.info(VariableA)
def VariableB = testRunner.testCase.testSteps["Test Step Name"].addAssertion("Contains")
Variable.setToken(VariableA)
```

This constitutes a block that inserts 3 Assertions for a single Test Step. 
If we want to create a Groovy Step that adds Assertions to multiple Test Steps at the same time (in our case, 45-258 Test Steps) we need to create a combination of blocks. 
Example from our projects: 

``` groovy
testRunner.testCase.testSteps["FA1-F1-STAR-STAR"]
.addAssertion("Invalid HTTP Status Codes")
.setCodes("400,401,402,403,404,500")
testRunner.testCase.testSteps["FA1-F1-STAR-STAR"]
.addAssertion("Valid HTTP Status Codes")
.setCodes("200")
def Request1 = testRunner.testCase.getTestStepByName('FA1-F1-STAR-STAR').testRequest.response.contentAsString
log.info(Request1)
def Assertion1 = testRunner.testCase.testSteps["FA1-F1-STAR-STAR"].addAssertion("Contains")
Assertion1.setToken(Request1)


testRunner.testCase.testSteps["FA1-F1-STAR-CON"]
.addAssertion("Invalid HTTP Status Codes")
.setCodes("400,401,402,403,404,500")
testRunner.testCase.testSteps["FA1-F1-STAR-CON"]
.addAssertion("Valid HTTP Status Codes")
.setCodes("200")
def Request2 = testRunner.testCase.getTestStepByName('FA1-F1-STAR-CON').testRequest.response.contentAsString
log.info(Request2)
def Assertion2 = testRunner.testCase.testSteps["FA1-F1-STAR-CON"].addAssertion("Contains")
Assertion2.setToken(Request2)


testRunner.testCase.testSteps["FA1-F1-STAR-COFF"]
.addAssertion("Invalid HTTP Status Codes")
.setCodes("400,401,402,403,404,500")
testRunner.testCase.testSteps["FA1-F1-STAR-COFF"]
.addAssertion("Valid HTTP Status Codes")
.setCodes("200")
def Request3 = testRunner.testCase.getTestStepByName('FA1-F1-STAR-COFF').testRequest.response.contentAsString
log.info(Request3)
def Assertion3 = testRunner.testCase.testSteps["FA1-F1-STAR-COFF"].addAssertion("Contains")
Assertion3.setToken(Request3)

etc.
etc.
etc.

```

One Groovy Script should contain approximately 100 blocks at maximum as it will not run if it contains too many lines. 
In our example, where we have 258 Test Cases we can create 3 Groovy Scripts in one Test Case: one targeting Test Steps 1-100, another targeting Test Steps 101-200 and another targeting Test Steps 201-258. 
We can add some simple code to have the first Groovy Script run the other two in the same Test Case, just to save time. 

``` groovy
testRunner.testCase.getTestStepByName("Name of the 2nd Groovy Script").run(testRunner, context)
testRunner.testCase.getTestStepByName("Name of the 3rd Groovy Script").run(testRunner, context)
```

Example from our projects:
``` groovy
testRunner.testCase.getTestStepByName("FA12 - Assertion Adding Groovy Script 101-200").run(testRunner, context)
testRunner.testCase.getTestStepByName("FA12 - Assertion Adding Groovy Script 201-258").run(testRunner, context)
```