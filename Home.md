# **INTRODUCTION**

**Title:** OOP Judge (an automated System for judging Object Oriented Programming code)

Team Members:
* Brandon Ramcharitar
* Rajiv Ramcharan
* Shivan Singh
* Kirsten Ramcharan
* Lillian Charles

Purpose:
The purpose of this project is to design and develop an automated system in java responsible for assessing Object Oriented Programming I assignments with a focus on efficiency and accuracy.

Project Scope:
Outline of Software Usage
Students will submit their assignments to the marker, who will then upload the submitted
assignments into the system. The marker will also provide the necessary test case file that
students’ code will be evaluated against. Additionally, the marker will provide a maximum
grade, which the system will use to calculate the score. The system would then execute the
assessment and generate a report. The report will include feedback on the student’s code, the
passing/fail tests and the final grade. The marker can then download the generated report which
can be distributed to students for review

Software Specifications
* The system will review all java files contained in the zipped folder after unpacking it and will take approximately 3 to 5 minutes to finish the full procedure.
* The procedure of the system will contain reviewing each class through predetermined test cases such as unit, integration and user acceptance tests.
* If a test case fails, the system will provide an error message highlighting the code snippet and comment on the expected result and the type of error that occurred.
* After all the test cases have been executed, the system will produce a pdf document listing each test case and their result from the user’s assignment


# **ANALYSIS**


# **DESIGN**
## Design Patterns Used:
### Factory Design Pattern**
**Overview**
This is a creational design pattern that provides an interface for creating objects in a superclass, but allows subclasses to alter the type of objects that will be created.

**Implementation**
This pattern is implemented in the [EvaluatorFactory](https://github.com/BrandyRumRum/Group13_Automarker/blob/main/automarker/src/main/java/project/EvaluatorFactory.java) Class. It uses the BaseEvaluator Class to return a specific instance of an evaluator subclass based on certain parameters or conditions. 

The class possesses a getEvaluator method which accepts a string parameter className which will be referenced to return the appropriate evaluator subclass.

![image](https://github.com/user-attachments/assets/354d2f14-a379-44ec-8ace-7e2c0b8e2014)

Benefits
This approach maintains consistency in the evaluation process while also providing flexibility to select and instantiate the appropriate evaluator at runtime.

### Template Design Pattern
**Overview**
This is a behavioral design pattern that defines a skeleton of an algorithm in an abstract superclass, allowing its subclasses to override specific steps of the algorithm without changing its structure.

**Implementation**
The [BaseEvaluator](https://github.com/BrandyRumRum/Group13_Automarker/blob/main/automarker/src/main/java/project/BaseEvaluator.java) Class serves as the abstract base which defines the skeleton for the evaluation logic. The subclasses provide specific implementation for different parts of the evaluation process.

**Subclasses**
There are 4 concrete subclasses:
* ChatBotEvaluator
* ChatBotGeneratorEvaluator
* ChatBotPlatformEvaluator
* ChatBotSimulationEvaluator

**Benefits**
This approach ensures:
* Flexibility to extend or modify evaluation logic in individual subclasses without changing the base code

### Observer Design Pattern


## Class Diagram
![image](https://github.com/user-attachments/assets/61e9d98d-cace-4f77-913a-e307cb000522)

# **IMPLEMENTATION**


# **TESTING AND EVALUATION**
**Demo Link:** https://youtu.be/KEMwfuTNG_k?si=gfp2Xipwcp2Ubn7E 