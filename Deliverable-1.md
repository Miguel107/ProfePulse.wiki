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

Each requirement shall possess the following characteristics:
- **Necessary:** The requirement defines an essential capability, characteristic, constraint, and/or quality factor. If it is removed or deleted, a deficiency will exist, which cannot be fulfilled by other capabilities of the product or process.
- **Implementation Free:** The requirement, while addressing what is necessary and sufficient in the system, avoids placing unnecessary constraints on the architectural design. The objective is to be implementation independent. The requirement states what is required, not how the requirement should be met.
- **Unambiguous:** The requirement is stated in such a way so that it can be interpreted in only one way. The requirement is stated simply and is easy to understand.
- **Consistent:** The requirement is free of conflicts with other requirements.
- **Complete:** The stated requirement needs no further amplification because it is measurable and sufficiently describes the capability and characteristics to meet the stakeholder's need.
- **Singular:** The requirement statement includes only one requirement with no use of conjunctions.
- **Feasible:** The requirement is technically achievable, does not require major technological advances, and fits within system constraints (e.g., cost, schedule, technical, legal, regulatory) with acceptable risk.
- **Traceable:** The requirement is upwards traceable to specific documented stakeholder statement(s) of need, higher tier requirement, or other source (e.g., a trade or design study). The requirement is also downwards traceable to the specific requirements in the lower tier requirements specification or other system definition artefacts. That is, all parent-child relationships for the requirement are identified in tracing such that the requirement traces to its source and implementation.
- **Verifiable:** The requirement has the means to prove that the system satisfies the specified requirement. Evidence may be collected that proves that the system can satisfy the specified requirement. Verifiability is enhanced when the requirement is measurable.

Requirements should state 'what' is needed, not 'how'. Vague and general terms shall be avoided. They result in requirements that are often difficult or even impossible to verify or may allow for multiple interpretations. The following are types of unbounded or ambiguous terms:
- Superlatives (such as 'best', 'most')
- Subjective language (such as 'user friendly', 'easy to use', 'cost effective')
- Vague pronouns (such as 'it', 'this', 'that')
- Ambiguous adverbs and adjectives (such as 'almost always', 'significant', 'minimal')
- Open-ended, non-verifiable terms (such as 'provide support', 'but not limited to', 'as a minimum')
- Comparative phrases (such as 'better than', 'higher quality')
- Loopholes (such as 'if possible', 'as appropriate', 'as applicable')
- Negative statements (such as statements of system capability not to be provided)

To describe each requirement, you should use the requirements writing template presented in section 5 Proposing a new requirements specification template (see: [Towards a new template for the specification of requirements in semi-structured natural language](https://www.researchgate.net/publication/339396006_Towards_a_new_template_for_the_specification_of_requirements_in_semi-structured_natural_language)).

Identify each requirement with a unique code. For example, FR01 (for functional requirements), PR02 (for performance requirements), UR03 (for usability requirements).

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
A requirement that defines the extent or how well, and under what conditions, a function or task is to be performed. These are quantitative requirements of system performance and are verifiable individually. Note that there may be more than one performance requirement associated with a single function, functional requirement, or task. Specify both the static and the dynamic numerical requirements placed on the software or on human interaction with the software as a whole. Static numerical requirements may include the following:
- The number of terminals to be supported;
- The number of simultaneous users to be supported;
- Amount and type of information to be handled.

Dynamic numerical requirements may include, for example, the numbers of transactions and tasks and the amount of data to be processed within certain time periods for both normal and peak workload conditions.

Each team must define at least 5 performance requirements.

### 3.5. Logical Database Requirements
Specify the logical requirements for any information that is to be placed into a database, including:
- Types of information used by various functions;
- Frequency of use;
- Accessing capabilities;
- Data entities and their relationships;
- Integrity constraints;
- Data retention requirements.

Each team must define at least 5 logical database requirements.

### 3.6. Design Constraints
A requirement that limits the options open to a designer of a solution by imposing immovable boundaries and limits (e.g., the system shall incorporate a legacy or provided system element, or certain data shall be maintained in an on-line repository). Specify constraints on the system design imposed by external standards, regulatory requirements, or project limitations.

## 4. Video
Add the link to the video, ensuring access: YouTube, Vimeo.
All members must appear in the video.
- Video length: minimum 5 minutes - maximum 10 minutes.
- Content of the video:
  - Name of project or team.
  - Problem / opportunity / need.
  - Team members.
  - Proposed solution (explain your value proposal).
  - Top 12 functional requirements (prioritization activity must be done first).

## 5. Project Management
Create the project in GitHub and record top 20 requirements.
Record weekly meetings (each student should answer: What did you do last week? What are you going to do this week? Are there any obstacles in the way?).
Report retrospective (the team must answer: What should we continue to do (best practices)? What should we start doing (process improvements)? What should we stop doin