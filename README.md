# Questions:

### 1. Complete the implementation of the template method design pattern as shown in the code above?
- Yes, I have completed the implementation of the template method design pattern as required.
### 2. Explain how the template design pattern enables you to enforce a fixed sequence of calls to the methods in your algorithm and override some of them?
- The templates design pattern enforces a fixed sequence that controls the OTP protection process. Subclasses can only override the three hook methods showDialog(), perform() and closeDialog().
- The abstract class 'Transaction' define the templates methods "executeProtectedTransaction()" and "executeTransaction()" that enforces a fixed sequence of operations. 'Transfer' class extends 'Transaction' class and override the three hook methods showDialog(), perform() and closeDialog() to their specific behaviours.
