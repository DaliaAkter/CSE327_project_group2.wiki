# **Software Requirements Specification for Online Notes Sharing Site:Notebook**

**Prepared by** 

**Dalia Akter-1711120642**

**Farjana Rahman Fahima-1721320642**

**Afsana Yeasmin Riza-1721267042**

November 20, 2020

North South University

Software Engineering (CSE - 327)





**Contents**

**1	Introduction                                                           2**
                                                                              

	1.1  Purpose-------------------------------------------------------2
	1.2  Intended Audience---------------------------------------------2
	1.3  Intended Use--------------------------------------------------2
	1.4  Product Scope-------------------------------------------------2
	1.5  Risk Definition-----------------------------------------------2


**2	Overall Description                                                      3**

                                                   
	2.1  User Classes and Characteristics------------------------------3
	2.2  Faculty:------------------------------------------------------3
	2.3  Students:-----------------------------------------------------3
	2.4  Admin:--------------------------------------------------------3
	2.5  User Needs----------------------------------------------------3
	2.6  Operating Environment-----------------------------------------3
	2.7  Constraints---------------------------------------------------4
	2.8  Technology Constraints:---------------------------------------4
	2.9  Interface Constraints:----------------------------------------4
	2.10 Safety and Security Constraints:------------------------------4
	2.11 Assumptions---------------------------------------------------4

**3	Requirements	                                                         5**


	3.1  Functional Requirements---------------------------------------5
	3.2  Non Functional Requirements-----------------------------------6
	3.3  Performance Requirements--------------------------------------6
	3.4  Security Requirements :---------------------------------------6
 

 






# **Chapter 1**

## **Introduction**

### **1.1   Purpose**

The purpose of developing this “Online Notes Sharing Site” project is to keep the students and teachers connected through a virtual platform even when they can not reach to the physical platform. The students belonging to different places, unable to attend regular classes get access to notes prepared by the students or faculties. It will provide facility to students to communicate with faculty regarding academics. Student takes notes manually which involves paper work.The manual system gives us less security ,some notes may be lost due to mismanagement.The purpose of this document is to build an online system to manage and share notes to ease the students struggles.


### **1.2    Intended Audience**
This website will mainly be used by the students and as well the faculties.
### **1.3      Intended Use**
this website will be used to share notes for different subjects among students and faculties.
### **1.4	Product Scope**

This will provide more flexibility in the existing learning platform structures. It provides a means of collabo- rative learning for the students and also promotes the distance learning.

### **1.5	Risk Definition**
 
* Poor internet connection can disrupt web browsing.
* Too many server request can cause server down.





# **Chapter 2**

## **Overall Description**

### **2.1	User Classes and Characteristics**

The system will be having 3 roles - Faculty, Student and Administrator.There will be a set of permissions associated with each role.

**2.1.1	Faculty:**

This role enables the user to create account, upload notes,delete his/her uploaded notes,view all notes,download notes,ask questions,answer questions,send view feedback.

**2.1.2	Students:**

This role enables the user to create account, view all notes, upload,download notes,delete own notes,ask questions,answer questions,send view feedback.

**2.1.3	Admin:**

This role enables the user to manage users (create, edit and delete) besides performing other administrative tasks such as monitoring the system operation, editing system configuration etc.

### **2.2	User Needs**

Students and faculties needs are sharing notes,delete,download notes and create their profile, sending feedback and ask questions about their queries. Admin needs to track users,view pending notes,control the system.

### **2.3	Operating Environment**

* Operating System Server: Window 10, Linux, UNIX.
* Client: Microsoft Internet Explorer or any web browser
* Back-End:Python,Sqlite database.
* Front-End: HTML,CSS,BOOTSTRAP,JAVASCRIPT.
 
* Processor: Intel Core i5
* RAM: 4GB
* Hard Disk: 640TB

### **2.4	Constraints**
**2.4.1	Technology Constraints:**

Proposed web application will be implemented with Python for front end design purpose For the database purpose, we can opt for Sqlite(database).

**2.4.2	Interface Constraints:**

Since, this is a Web based application so it should work on major browsers like Internet explorer, Mozilla Firefox, Google Chrome, Opera etc.

**2.4.3	Safety and Security Constraints:**

Since, application is intended for the authenticated users only, so anonymous person should not be able to access and operate over the user data.

### **2.5	Assumptions**

* Users have proper internet connection.
* Users can read and write English.
* Users have smart devices.
* Users are familiar with web browsing.






# **Chapter 3**

## **Requirements**

### **3.1	Functional Requirements**
** User Story(features+ acceptance criteria):**
1.	**As a user**(Student/Faculty), **I want to** be able to register online ,**so that** I can create account and access the website.


**Confirmation:**
* User have to fill all the required information to create account. 
* User will have to provide full name , email, contact no, student/teacher, password to submit the form.
* User will receive a notification email after successful registration.
2.	**As a user**(Student/Faculty), **I want to** upload notes, **so that** I can share them with others.


**Confirmation:**
* User will select the file from device.
* User will select file type(pdf,ppt,doc etc),branch,subject name and description of the notes.
* Pressing submit button user will receive confirmation message.
3. **As a user**(Student/Faculty), **I want to** view all/my notes, **so that** I can retrieve or re-upload them. 


**Confirmation:**
* User can access the notes after registration process. 
* Registered User will see own uploaded and accepted file lists and other’s files .
* User will see the details of files such as file owner email id, uploaded date, description , subject etc.
4.	**As a user**(Student/Faculty),**I want to** download notes, **so that** I can access them offline and print them.


**Confirmation:**
* Registered user can download notes by pressing download link.
* User will be able to download file in (pdf,ppt,doc etc)format.
5.	**As a user**(Student/Faculty), **I want to ** search notes, **so that** I can find them quickly without wasting time.


**Confirmation:**
* Registered user will search the notes with the file name and result will be shown if the searches matched any.
6.	**As a user**(Student/Faculty), **I want to ** delete my notes, **so that** I can remove them for all.


**Confirmation:**
* Registered user will be able to delete his/her uploaded notes only . 
* User can not be able to delete other notes as they are not uploaded by him.
7.	**As a user**(Student/Faculty), **I want to** ask questions or pass comments, **so that** I can communicate with others. 

**Confirmation:**

8.	**As a user**(Admin), **I want to** view notes, **so that** I can access them.


**Confirmation:**
 
* Admin can see all the notes(requested notes, pending notes lists, accepted, rejected notes). 
* Can accept/delete requested notes. 
* Accepted notes will be shown to other members. 
* If ones note is rejected by admin which note does not see in view all notes, If admin again wants to accept the rejected notes admin can do and that time the note is shown in view all list.
9.	As a user(Admin), I want to view user information. Acceptance criteria:

### **3.2      Non Functional Requirements**

**3.2.1	Performance Requirements :**

The application should be able to operate on all major web-browsers with all of its fundamental functions . It should not slow-down the system even at peak hours without affecting the quality of service of the system.

**3.2.2	Security Requirements :**

•	The server on which the web application will have its own security to prevent unauthorized write/delete access.
•	The system should provide a secure login to the users by using advanced secure login algorithms and provide access only to the authorized users as security is the key requirement of this system.
•	The user ID and the password should not be shared with anyone (students/faculty/or anyone else).
