# Requirements Specifications Document

## 1. Introduction

### 1.1. Purpose
At EAFIT University, the process of selecting a schedule is a crucial moment for students, as it not only defines the class timings but also involves choosing the teachers who will educate them for an entire semester. Despite being such an important decision, the information about teachers is often scarce or nonexistent. Therefore, a web application will be developed to enable students to make well-informed decisions, thereby increasing their satisfaction with the chosen teachers.

### 1.2. Scope
The web application, named ProfePulse, will allow students to search for and access teachers profiles, where they will find reviews left by other students and can also upload their own. The aim is to provide students with sufficient information about the teachers they will choose for the upcoming semester, thereby increasing the likelihood of greater satisfaction with their decision.

### 1.3. Product Overview

#### 1.3.1. Product Perspective
ProfePulse is an independent web application designed to assist students in selecting their teachers based on peer reviews. it provides valuable information to help students make better-informed decisions. The following constraints and interfaces must be considered:

* System Interfaces: As an independent system, ProfePulse does not directly interface with the university’s registration system. Manual data input or scraping tools might be used for updating teacher profiles and class schedules.
* User Interfaces: Intuitive web-based interface for students to search, view, and review teacher profiles. Administrative interface for managing content and user accounts.
* Hardware Interfaces: Servers capable of handling high traffic during peak times, with redundancy to ensure reliability.
* Software Interfaces: The system may utilize APIs for external data sources or internal functionalities, but does not connect with the university’s systems.
* Communications Interfaces: Secure HTTP/HTTPS protocols for data transmission. Support for email notifications and alerts.
* Memory: Adequate server memory to support database operations and user interactions without performance degradation.
* Operations: 24/7 availability with maintenance windows scheduled during off-peak hours.
* Site Adaptation Requirements: Deployment on dedicated servers or a trusted cloud provider, with scalability to handle future growth.

#### 1.3.2. Product Functions

#### 1.3.3. User Characteristics
####  User Characteristics
#### Students:
* Familiar with basic web navigation and search functionalities.
* Seeking detailed information about teachers to make informed decisions.
#### Administrators:
* Moderate to high technical expertise.
* Responsible for managing user accounts, teacher profiles, and review content.

#### 1.3.4. Limitations
Provide a general description of any other items that will limit the supplier's options, including:
- Regulatory policies;
- Hardware limitations (e.g., signal timing requirements);
- Interfaces to other applications;
- Parallel operation;
- Audit functions;
- Control functions;
- Signal handshake protocols (e.g., XON-XOFF, ACK-NACK);
- Quality requirements (e.g., reliability);
- Criticality of the application;
- Safety and security considerations;
- Physical/mental considerations.
#### Regulatory Policies:
* Reviews must adhere to an appropriate language and conduct (e.g., no disrespect, insults, etc.).
#### Hardware Limitations:
* Server capabilities must support peak usage times, especially during course registration periods.
#### Parallel Operation:
* The system should support multiple users simultaneously without performance degradation.
#### Quality Requirements:
* High reliability and availability, especially during critical periods like course selection.
####Control Functions:
* Administrative Control: Administrators must have robust control functions to manage user accounts, teacher profiles, and reviews. This includes the ability to add, edit, or remove content and suspend or ban users who violate policies.
####Signal Handshake Protocols
* Communication Protocols: The system should use secure communication protocols (HTTP/HTTPS) for data transmission between the client and server to ensure data security and integrity.
####Criticality of the Application
* High Availability: Given its importance in helping students make informed decisions about their courses, ProfePulse must be available 24/7 with minimal downtime.
* Impact on Student Satisfaction: The accuracy and reliability of the information provided directly impact student satisfaction and academic performance.
####Interfaces to Other Applications:
* Lack of Direct Integration: ProfePulse will not directly interface with the university’s existing registration or academic systems. Manual data input or scraping tools might be necessary to keep teacher profiles and class schedules updated.
### 1.4. Definitions
* API (Application Programming Interface): A set of protocols for building and interacting with software applications.
* HTTP/HTTPS (HyperText Transfer Protocol/Secure): Protocols for transmitting data over the web, with HTTPS providing a secure layer.
* Redundancy: The inclusion of extra components that are not strictly necessary to functioning, used to increase reliability.
* Scalability: The capability of a system to handle a growing amount of work or its potential to accommodate growth.
* SRS (Software Requirements Specification): A document that describes the functionalities and constraints of a software system.
* User Interface (UI): The space where interactions between humans and machines occur, particularly the design of web pages in this context.

## 2. References
a) Sample Input/Output Formats:
   - Sample Input:
     - A student searches for a professor by name or subject.
     - A student uploads a review of a professor, including rating and comments.
   - Sample Output:
     - Displays a list of professors that match the search criteria, with their respective ratings and reviews.
     - Confirmation message after a review has been successfully submitted.
   
b) Supporting or Background Information:
   - As a reference, we can consider the page created at the University of Los Andes for the same purpose of facilitating the process of choosing professors. This page has shown such good results that it has been extended from the University of Los Andes to universities like the National University, University of Rosario, and Pontifical University.

c) Description of the Problems to be Solved by the Software:
   - Lack of reliable and easily available information about professors at EAFIT University.
   - Difficulty for students to make informed decisions when selecting professors for their courses.
   - Higher likelihood of student dissatisfaction due to poorly informed choices.

## 3. Specific Requirements

### 3.1. External Interfaces
#### Inputs
##### Registration Form
* Name of item: Registration Form
* Description of purpose: Allow users to register on the system.
* Source of input or destination of output: User
* Valid range, accuracy, and/or tolerance: Must contain a valid EAFIT email.
* Units of measure: Text
* Timing: Real-time, at the moment of registration
* Relationships to other inputs/outputs: Sends data to the authentication system and the user database.
* Screen formats/organization: Text fields for email and password, registration button.
* Window formats/organization: Modal window or dedicated registration screen.
* Data formats: Plain text for email and password.
* Command formats: Submit button ("Register").
* End messages: Success message ("Registration complete") or error message ("Invalid email").
##### Login Form
* Name of item: Login Form
* Description of purpose: Allow users to access their accounts.
* Source of input or destination of output: User
* Valid range, accuracy, and/or tolerance: Must contain a valid EAFIT email and correct password.
* Units of measure: Text
* Timing: Real-time, at the moment of login
* Relationships to other inputs/outputs: Sends data to the authentication system.
* Screen formats/organization: Text fields for email and password, login button.
* Window formats/organization: Modal window or dedicated login screen.
* Data formats: Plain text for email and password.
* Command formats: Submit button ("Login").
* End messages: Success message ("Login successful") or error message ("Invalid email or password").
##### Teacher Search Form
* Name of item: Teacher Search Form
* Description of purpose: Allow users to search for teachers by name, department, or subject.
* Source of input or destination of output: User
* Valid range, accuracy, and/or tolerance: Valid text strings for the search fields.
* Units of measure: Text
* Timing: Real-time, at the moment of search
* Relationships to other inputs/outputs: Sends data to the search system.
* Screen formats/organization: Text fields for name, department, and subject, search button.
* Window formats/organization: Search bar at the top of the page or dedicated section.
* Data formats: Plain text.
* Command formats: Submit button ("Search").
* End messages: List of search results or message ("No results found").
##### Review and Rating Form
* Name of item: Review and Rating Form
* Description of purpose: Allow users to write and upload reviews and ratings for teachers.
* Source of input or destination of output: User
* Valid range, accuracy, and/or tolerance: Ratings on a scale of 1 to 5 stars; text for reviews.
* Units of measure: Stars (rating), text (reviews)
* Timing: Real-time, at the moment of submitting reviews
* Relationships to other inputs/outputs: Sends data to the reviews database.
* Screen formats/organization: Text field for reviews, star selection for rating, submit button.
* Window formats/organization: Section within the teacher's profile.
* Data formats: Plain text and numeric value for stars.
* Command formats: Submit button ("Submit review").
* End messages: Success message ("Review submitted") or error message ("Error submitting review").
#### Outputs
##### Teacher Profile
* Name of item: Teacher Profile
* Description of purpose: Display detailed information about the teacher, including reviews and ratings.
* Source of input or destination of output: Teachers and reviews database
* Valid range, accuracy, and/or tolerance: N/A
* Units of measure: N/A
* Timing: Real-time, when accessing the profile
* Relationships to other inputs/outputs: Displays data from search and reviews inputs.
* Screen formats/organization: Teacher information, reviews, average rating.
* Window formats/organization: Dedicated teacher profile page.
* Data formats: Text, numeric values (rating).
* Command formats: N/A
* End messages: N/A
##### Admin Panel
* Name of item: Admin Panel
* Description of purpose: Allow administrators to manage users, reviews, and teachers.
* Source of input or destination of output: System database
* Valid range, accuracy, and/or tolerance: N/A
* Units of measure: N/A
* Timing: Real-time, when accessing the panel
* Relationships to other inputs/outputs: Interacts with all data inputs of the system.
* Screen formats/organization: Sections for managing users, reviews, and teachers.
* Window formats/organization: Administrative panel with different tabs or sections.
* Data formats: Text, numeric values.
* Command formats: Action buttons (e.g., "Delete", "Edit").
* End messages: Confirmation messages for actions (e.g., "User deleted", "Teacher updated").



### 3.2. Functions
* FR01: The system shall provide the administrators with the ability to add new teachers to the system providing names, departments and subjects they teach.
* FR02: The system shall provide the users with the ability to write and upload reviews about the teachers.
* FR03: The system shall provide the users with the ability to search for teachers by name, department or subject.
* FR04: The system shall provide the users with the ability to see a detailed teacher profile including past reviews, ratings and class statistics.
* FR05: While an user is on the teacher's profile the system shall display reviews wrote by users.
* FR06: The system shall provide the administrators with the ability to edit or remove teachers from the database.
* FR07: The system shall provide the administrators with the ability to remove inappropriate reviews.
* FR08: The system shall provide the user with the ability to register using an EAFIT´s email.
* FR09: The system shall provide the administrators with the ability to suspend or ban users. 
* FR10: The system should provide the users with the ability to sort or filter teachers  by average rating. 
* FR11: The system should  provide the users with the ability to edit or delete their own reviews.
* FR12: The system should provide the users with the ability to have anonimity in their own reviews.
* FR13: After the user submits the email to register, the system could send a verification email to confirm registration. 
* FR14: The system could provide the users with the ability to send direct messages to other users.
* FR15: While an user is on the teacher´s profile the system   should display the average rating of the teacher
     

### 3.3. Usability Requirements
Define usability (quality in use) requirements. Usability requirements and objectives for the software system include measurable effectiveness, efficiency, and satisfaction criteria in specific contexts of use.

Each team must define at least 5 usability requirements.

* UR01: The system shall display confirmation messages for actions like submitting reviews, registering, and editing profiles.
* UR02: The system should have an user-friendly interface easy to navigate. 
* UR03: The system should maintain a consistent layout and design throughout all pages and features.
* UR04: The interface should be clean and free of unnecessary elements that could distract users or complicate the task at hand.
* UR05: The system shall help users avoid mistakes by asking for confirmation before performing irreversible actions, such as deleting a review, to prevent accidental deletions.
### 3.4. Performance Requirements
* PR01: The system must be able to support at least 50 different terminals simultaneously.
* PR02: The system must be able to support at least 100 concurrent users during peak hours.
* PR03: The system must be able to handle and store up to 10,000 reviews and ratings.
* PR04: The system must be able to process at least 50 transactions per minute under normal conditions and 100 transactions per minute under peak load conditions.
* PR05: The load time of any page in the system must not exceed 2 seconds under normal conditions and 5 seconds under peak load conditions.
* PR06: Ratings and reviews must update in real-time, reflecting any changes within 5 seconds of their submission.

### 3.5. Logical Database Requirements
* LDR01: The system must store and manage information for users (user ID, name, email address, encrypted password), teachers (teacher ID, name, subjects, ratings), reviews and ratings (review ID, user ID, teacher ID, rating, comment, date), and subjects (subject ID, subject name).
* LDR02: The information of reviews and ratings must be frequently accessed every time users visit a teacher's profile, while user information is accessed during login and registration.
* LDR03: Users must have access to their own reviews and ratings, and administrators must have access to all information to manage the system.
* LDR04: The system must establish relationships between data entities, such as the one-to-many relationship between users and reviews, and between teachers and reviews.
* LDR05: The system must ensure data integrity through constraints such as the uniqueness of user email addresses, the validation of the existence of subjects, and the restriction of ratings between 1 and 5 stars.
* LDR06: The system must retain information on users, teachers, reviews, and activities for a minimum period of five years, allowing for future consultation and auditing.

### 3.6. Design Constraints
* DC01: The system must integrate and utilize EAFIT's official email system for user registration and authentication. Only users with email addresses ending in @eafit.edu.co will be allowed to register.
* DC02: All information, including user data, teacher data, reviews, and ratings, must be stored in a secure online repository that complies with information security standards.
* DC03: The system must implement automatic filters and manual moderation to ensure that comments made by users do not contain disrespectful language, offensive content, or insults. Comments that do not comply with these rules will be deleted or not allowed to be published.
* DC04: The system must include a disclaimer stating that it is not responsible for the veracity of the comments and ratings published, as these represent personal and subjective opinions of the students.

## 4. Video
* [ProfePulse](https://youtu.be/8ou88KCFHiE)

## 5. Project Management
Create the project in GitHub and record top 20 requirements.
Record weekly meetings (each student should answer: What did you do last week? What are you going to do this week? Are there any obstacles in the way?).
Report retrospective (the team must answer: What should we continue to do (best practices)? What should we start doing (process improvements)? What should we stop doin