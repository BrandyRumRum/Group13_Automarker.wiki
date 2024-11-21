# **INTRODUCTION**

**Title:** OOP Judge (an automated System for judging Object Oriented Programming code)

Team Members and Contribution:
* Brandon Ramcharitar - Worked on ChatBotPlatformEvaluator, ChatBotSimulationEvaluator and FeedbackPDFGenerator
* Rajiv Ramcharan - Worked on BaseEvaluator, EvaluatorFactory and AutoMarkerMain
* Shivan Singh - Worked on ChatBotEvaluator and ChatBotGeneratorEvaluator
* Kirsten Ramcharan - Worked on ZipHandler
* Lillian Charles - Worked on JUnit Tests

Purpose:
The purpose of this project is to design and develop an automated system in java responsible for assessing Object Oriented Programming I assignments with a focus on efficiency and accuracy.

Project Scope:

Outline of Software Usage:
Students will submit their assignments to the marker, who will then upload the submitted assignments into the system. The marker will also provide the necessary test case file that students’ code will be evaluated against. Additionally, the marker will provide a maximum grade, which the system will use to calculate the score. The system would then execute the assessment and generate a report. The report will include feedback on the student’s code, the passing/fail tests and the final grade. The marker can then download the generated report which can be distributed to students for review

Software Specifications
* The system will review all java files contained in the zipped folder after unpacking it and will take approximately 3 to 5 minutes to finish the full procedure.
* The procedure of the system will contain reviewing each class through predetermined test cases such as unit, integration and user acceptance tests.
* If a test case fails, the system will provide an error message highlighting the code snippet and comment on the expected result and the type of error that occurred.
* After all the test cases have been executed, the system will produce a pdf document listing each test case and their result from the user’s assignment


# **ANALYSIS**
## Major Requirements
### Functional
**The automatic marking system must be able to:**
* Parse zipped files.
* Distinguish Java source files from other file types.
* Test the submitted Java files using relevant test data and compare the output to expected results.
* Produce feedback based on the comparison.
* Generate PDF documents.

### Non-Functional
**The system should be able to:**
* Parse the submitted files and run the test cases in reasonable timing.
* Handle failed test cases in such a manner as to indicate the causes for failure.

### Restrictions
**The system is restricted to:**
* Submissions written in the Java programming language, for the given Object Oriented Programming I assignment.

## Use Case
**Use Case:** Marking a Student Submission

**Actors:**
* **Primary Actor:** Marker
* **Secondary Actor:** Automatic Marking System

**Description:** This use case begins when the marker opens the automarker to input a student’s submitted assignment. If the assignment passes all or most test cases, a passing grade is noted for the submission. If the assignment passes none or less than the required amount of test cases, then a failing grade is noted for the submission.

**Assumptions:**
* The submitted file is properly named in the required format.
* All data required for marking the submission are included in the test data or the student submission file.

**Process:**
1. The Marker launches the automatic marking system (“the system”) and inputs the name of the submitted zipped file to be marked, as well as the destination folder for the extracted files.
2. The system checks the submission using the provided test cases.
3. Feedback on the test case results as compared to expected results is generated and compiled into a PDF document.
4. A check for passed test cases along with their weight for grading is carried out and a grade is assigned.
5. The marker applies the assigned grade to the student’s assignment in the course records.

## Target Students
The automatic marking system is to be used for marking the assignments of students pursuing Object Oriented Programming I, which is a Level II course at the Undergraduate level. It is assumed that the students have a solid grasp of programming concepts and the Java programming language.
 

# **DESIGN**
## Design Patterns Used:
### Factory Design Pattern
**Overview**
This is a creational design pattern that provides an interface for creating objects in a superclass, but allows subclasses to alter the type of objects that will be created.

**Implementation**
This pattern is implemented in the [EvaluatorFactory](https://github.com/BrandyRumRum/Group13_Automarker/blob/main/automarker/src/main/java/project/EvaluatorFactory.java) Class. It uses the BaseEvaluator Class to return a specific instance of an evaluator subclass based on certain parameters or conditions. 

The class possesses a getEvaluator method which accepts a string parameter className which will be referenced to return the appropriate evaluator subclass.

![image](https://github.com/user-attachments/assets/354d2f14-a379-44ec-8ace-7e2c0b8e2014)

**Benefits**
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
**Overview**
This is a behavioral design pattern that is used to form relationships between objects at runtime. It defines a one-to-many dependency between objects so when one object's state changes, all its dependents are notified and updated automatically.

**Implementation**
This pattern is implemented within the code of the BaseEvaluation via the notifyObserver method which accepts a string parameter issue. The feedback string Arraylist in this case acts as the Subject. The observers are essentially entries in this list. The entries collect notifications about issues. When an issue is detected, notifyObserver is invoked to store the issue, which mirrors the notification behaviour of the Observer Pattern.

![image](https://github.com/user-attachments/assets/c7ab0c9e-e6b5-4526-b89b-055e1247b9f8)


## Class Diagram
![image](https://github.com/user-attachments/assets/61e9d98d-cace-4f77-913a-e307cb000522)


# **IMPLEMENTATION**

To successfully use the OOP Judge, the following steps can be used to run and setup the requirements.

**1. Download and open the Project**

* Download the project file ad a zip
* Extract the zip file and open the automarker folder in your IDE of choice.

**2. Prepare Student Files**

* Ensure the student files are correctly names and zipped.
* Place the zipped student files in A1 Files folder which can be found via the following directory: `src\main\java\project\A1_Files`
**IMPORTANT**
The students zip file **MUST** contain a parent folder which contains their assignment files. The automarker will not work otherwise.


**3. Running the AutoMarker**

* Locate and run the AutoMarkerMain class in your IDE. During execution, Feedback will be generated and stored

**4. Reviewing Feedback**

* After execution, a pdf file containing feedback will be generated and can be located in the Feedback folder via the following directory
`src\main\java\project\A1_Files\Feedback`

**5. SetUp and Run JUnit Tests**

To Perform JUnit tests,
* Open the JUnit test file and substitute the relevant information at the top of the file
Import the following path and observe the output to see which tests pass or failed.
`project.FName_LName_ID_A1.ChatBotPlatform;`

**Key Notes**
* Ensure all file paths are correct
* Follow the naming conventions and the folder structure strictly for the automarker to function properly.

# **TESTING AND EVALUATION**
## Test Cases

For testing of the implementation of OOP Judge, three test submissions were sourced. They were placed into the judge system and the programs were executed. These submissions fell into three different test cases.

* **Most Accurate:** The results from this test are expected to achieve the highest level of precision, with the majority of test cases passing successfully. This indicates a well-functioning implementation that closely aligns with the expected behavior.

* **Partially Correct:** The results from this test are expected to show a mix of passing and failing test cases, with neither outcome significantly outweighing the other. This suggests that the implementation is partially functional but requires further refinement.

* **Mostly Incorrect:** The results from this test are expected to predominantly fail, indicating significant issues in the implementation. This accuracy level highlights the need for substantial debugging and corrections.

**Demo Link:** https://youtu.be/KEMwfuTNG_k?si=gfp2Xipwcp2Ubn7E 