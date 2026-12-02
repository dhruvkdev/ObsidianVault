Because of human error, there will be a bug or fault in the code and if that bug/fault is executed, it becomes a failure.

It is done to find bugs in the code and to verify that the code is doing exactly what the customer has asked us to do.

It is generally very difficult to completely test the software by exhaustion so we have to write the test cases wisely so the minimum test cases give us the maximum reliability.

- Testing must be based on user requirements.
- Test time, resource cost is limited.
- It is impossible to test entire input space.
- Testing must start after a proper test plan.
- The possibility of existence of more error in a module is directly proportional to the error already being found.
- Testing must be done by a third party (at least not the developer)
- Tester must have destructive attitude towards the code.


### Unit Testing
It is the first level of testing involving testing of the individual components or the unit of the code which ensures they work correctly in isolation. It is concerned for testing only a single component or unit of that module.

![[Pasted image 20261203012536.png]]

Test cases: Writing small different test cases that covers different input scenarios and edge cases for each unit of code.


### Integration Testing
Individual software is combined and tested as a group.
To check there is no error in parameter passing when one module interacts with other module etc.

![[Pasted image 20261203012944.png]]

**Big Bang Integration Testing**: all modules are integrated simultaneously and tested as a complete system in non incremental integration approach.

**Top Down Approach**: Top level are tested first and then the lower level are tested step by step after that.
*Stub Modules* may be used to simulate the effect of lower level modules that have not yet been integrated.

**Bottom Up Approach**: Lower level modules are tested first and then the higher level modules.
*Driver Modules* may be used to simulate the effect of higher level modules that have not yet been integrated.

**Sandwich / Hybrid Approach**: The combination of top down and bottom up approach is called sandwich approach.


### System Testing
Complete and integrated software system as a whole is tested to evaluate its compliance with the SRS.
It may include functional testing, usability testing, performance testing, security testing and compatibility testing.

### User Acceptance Testing
Final phase of the software testing before deployment.



### Regression Testing
TO ensure that the previously developed and tested software still functions as expected after making changes such as updates or bug fixes.



**Black Box Testing (Validation)**: are we making the right product. We check only the output corresponding to the input.

**White Box Testing (Verification)**: are we making the product right. We check the implementation, functions, procedure etc.

**Alpha Testing**: Any type of testing performed from the developer's end is called alpha testing.
**Beta Testing**: Any type of testing performed on the customer's end is called beta testing. We work on the real world data here.

**Stress Testing**: Also known as endurance testing. These are black box tests which are designed to impose a abnormal and even illegal input conditions so as to stress the capabilities of the software.


