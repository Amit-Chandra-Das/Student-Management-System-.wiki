# Software Requirements Specification for:
## Student Management System
Prepared by:

 Amit Chandra Das – (2014242642)

 Md. Rakibul Islam – (2131604642)

 Sohan Mondal – (2132443642)

 Al Nahian Niloy – (2031445642)

***



### North South University
### 30, September 2024


***
#  Chapter - 1
## 1. Introduction

The project is titled **"Student Management System"** and includes three key roles: 1) Head of Department (HOD), 2) Student, and 3) Staff. The HOD can add staff, students, courses, subjects, and sessions, as well as view student attendance, approve or reject new student applications, and read feedback provided by students. Staff members are responsible for recording attendance, viewing and updating it, adding student results, and providing feedback. Students can view their attendance, check results, and submit feedback through the system.

## 1.1 Purpose

The **Student Management System** aims to provide a comprehensive and efficient digital solution for educational institutions, streamlining student information management, administrative tasks, and communication between various stakeholders. The software simplifies the processes of student enrollment, course registration, attendance tracking, grading, and communication, ensuring a user-friendly interface for administrators and students alike.

## 1.2 Intended Audience

This system is designed for the following user roles:

* 	**Head of Department (HOD)**

* 	**Student**

* 	**Staff**

### Head of Department (HOD): 

* The HOD has access to a dashboard that displays an overall summary of their work. 

       =>The HOD can see the total number of students, staff, courses, and subjects.
       
       =>They can add staff, students, courses, subjects, and sessions.

       =>The HOD can review attendance records, accept or reject new student 
         applications, and read student feedback.

### Student: 

* Students can: 
   
       =>View their attendance records 
           
       =>Check their results 
     
       =>Submit Feedback 

### Staff: 

 * Staff members can: 
 
         =>Record and view attendance 

          =>Add student results 

           =>Apply for leave 

            =>Submit feedback to the HO

## 1.3 Intended Use 

The **Student Management System** is built to serve three main user groups: HOD, students, and staff members, each with functionalities specific to their role within the institution. 

### Head of Department (HOD): 

*  **Access to Department Data:** The HOD can view department statistics, including 
     enrollment, course offerings, faculty assignments, and student performance trends. 

* **Course Management:** The HOD can manage course offerings, update curriculums, and 
     assign teachers to courses. 

* **Monitoring Performance:** The HOD can track students' grades, attendance, and 
    progress to identify trends or areas for improvement. 

* **Communication:** The system enables the HOD to communicate directly with staff and 
    students through announcements and messages. 

### Students: 
* **Personal Information Access:** Students can log in to view their class schedules, 
    assignments, grades, and attendance records. 

* **Course Enrollment:** Students can register for courses and manage their academic 
    schedules. 

* **Assignment Submission:** Students can submit assignments digitally and track 
    deadlines. 

* **View Grades:** The system provides students with access to their grades for 
    individual assignments and overall courses. 

* **Communication:** Students can communicate with teachers and peers through the 
    platform, ask questions, and participate in discussions.

### Staff Members: 
* **Attendance Tracking:** Staff members can take and record student attendance for 
    their classes. 

* **Grading and Assessment:** Teachers can input grades, evaluate assignments, and 
    maintain records of student performance. 

* **Communication:** Staff can communicate with students, other staff, and the HOD 
    through the system. 

* **Class Management:** Staff can manage class schedules, room assignments, and 
    curriculum materials. 

* **Reporting:** The system allows staff to generate reports on attendance, grades, and 
    student progress to facilitate decision-making. 

The **Student Management System** serves as a centralized platform that empowers the HOD, students, and staff by providing tools for managing courses, tracking performance, 
communicating effectively, and streamlining administrative tasks. 

## 1.4 Product Scope

1. **User Authentication and Authorization:**

     * Secure authentication and role-based access control to ensure users access only 
      the features relevant to their roles. 
     

2. **Dashboard and Overview:**

     * A personalized dashboard for each user group, displaying essential information 
      and easy access to key functionalities. 
     

3. **Head of Department Module:**

    * **Course Management:** The HOD can manage courses, assign teachers, and 
     update curricula. 

    * **Faculty Assignment:** Assign teachers to courses and monitor teaching 
     assignments.
 
    * **Student Performance Monitoring:** Analyze student data such as grades and 
      attendance to identify trends and areas for improvement. 

    * **Communication:** Facilitate communication with staff and students via 
       announcements and messages. 
   

4. **Student Module:**

      * **Personal Information:** Students can view and update their personal details, 
      including contact information. 

     * **Course Enrollment:** Students can search for and enroll in courses, manage 
       their schedules, and view elective options. 

      * **Assignment Submission:** Students can submit assignments digitally and receive 
         deadline notifications. 

      * **Grades and Progress:** Students can view grades and track their academic 
         progress. 

      * **Communication:** Students can interact with teachers and classmates, 
          participate in discussions, and seek help when needed. 

5. **Staff Module:**

     * **Attendance Tracking:** Tools for recording and managing student attendance. 

     * **Grading and Assessment:** Staff can input grades and evaluate assignments, 
        maintaining accurate records. 

     * **Communication:** Enables communication with students, other staff, and the 
          HOD. 

      *  **Class Management:** Manage class schedules, room assignments, and curriculum 
         materials. 

      * **Reporting:** Generate reports on attendance, grades, and student progress to 
        support decision-making. 

6. **Common Features:**

   * **Secure Data Storage:** Protect sensitive student information and academic data. 

   * **Notifications:** Provide notifications for important events, deadlines, and 
       announcements. 

   * **Search and Filters:** Enable users to search for courses, students, staff 
       members, and other data. 

   * **User Profiles:** Allow users to create and update their profiles, including 
     personal details and preferences.

# Chapter 2 

## 2.1 Overall Description 

The "Student Management System" is a comprehensive digital solution aimed at streamlining and enhancing academic processes within educational institutions. This system is designed to cater to the needs of three primary user groups: the Head of Department (HOD), students, and staff. It provides an integrated platform for efficient administration, communication, and academic record-keeping. 

**Objectives:** The primary goal of the "Student Management System" is to create a centralized and user-friendly environment that meets the specific requirements of each user group. By automating administrative tasks, improving communication, and enhancing data accuracy, the system aims to significantly improve the efficiency and effectiveness of educational institutions. 

**Features and Functionalities:**

 * **User Authentication and Role-Based Access:** Users log in with secure credentials and are given role-specific access to the system. Administrators (HOD and staff) can manage administrative functions, while students access their academic information. 

 * **Head of Department (HOD) Module:**

   **Course Management:** HODs can oversee course offerings, assign instructors, and 
     update curriculum details. 

   **Faculty Assignment:** Assigns instructors to specific courses and monitors 
     teaching assignments. 

   **Performance Monitoring:** Allows HODs to analyze student grades, attendance, 
     and trends to make informed decisions.
 
   **Communication:** Facilitates announcements and messages to staff members and 
     students. 

  * **Student Module:** 

    **Personal Information:** Students can access and update their profiles and contact 
      information.
 
    **Course Enrollment:** Enables students to enroll in courses, view electives, and 
      manage their schedules. 

    **Assignment Submission:** Students can submit assignments, receive notifications, 
     and manage deadlines. 

     **Grades and Progress:** Allows students to monitor their academic performance. 

     **Communication:** Enables interaction with teachers and peers through discussion 
       forums. 

  * **Staff Module:** 

    **Attendance Tracking:** Records student attendance and maintains accurate 
    records. 

     **Grading and Assessment:** Allows staff to enter grades and evaluate assignments. 
      
     **Communication:** Facilitates engagement with announcements and messages 
       between staff, students, and HODs.
 
     **Class Management:** Manages class schedules, room assignments, and curriculum 
      materials. 

     **Reporting:** Generates reports on attendance, grades, and student performance. 

**Common Features:**

    Secure Data Storage: Ensures safe storage of student information, course 
     details, and grades.
 
    Notifications: Sends reminders for announcements, assignments, and important 
       dates. 

    Search and Filters: Provides a search feature with filters to easily find 
       courses, students, or staff members. 

    User Profiles:Allows users to create and manage their profiles, including 
       personal information and preferences. 

**Benefits:**

   The **"Student Management System"** offers numerous advantages, such as: 

   * **Efficiency:** Reduces manual administrative tasks, improving overall productivity.
 
   * **Accuracy:** Centralized data management minimizes errors, ensuring accurate record
                keeping. 

   * **Communication:** Enhanced communication tools improve interactions between users. 

   * **Convenience:** Students can access academic information and submit assignments 
               online. 

   * **Transparency:** Users can easily track student progress, attendance, and 
     performance. 

   * **Compliance:** The system adheres to data protection and privacy regulations.
 
By addressing the unique needs of HODs, students, and staff, this system provides an integrated platform that promotes efficiency, organization, and improved academic management within educational institutions. 

# 2.2 User Needs

* **Head of Department (HOD) User Needs:**

   **Course Management:** Efficiently manage course offerings, instructor 
     assignments, and curriculum updates. 

    **Performance Insights:** Access real-time data on student grades, attendance, and 
      progress. 

    **Faculty Assignment:** Assign qualified instructors to courses and balance teaching 
      loads. 
     
     **Communication:** A platform for sharing important announcements and messages 
       with staff and students.
 
     **Data Analysis:** Tools to analyze performance trends and make informed 
      decisions. 

* **Student User Needs:**
   
   **Course Information:** Access detailed course schedules and prerequisites for 
     informed course selection.
 
    **Assignment Submission:** Submit assignments digitally, track submission 
     deadlines, and progress.
 
    **Grades and Progress:** View grades, feedback, and overall academic progress. 

    **Communication:** Engage with teachers and peers through discussion forums for 
       collaborative learning. 

    **Personal Information:** Access and update personal profiles, contact details, 
        and academic history.


* **Staff User Needs:** 

  **Attendance Tracking:** Efficiently record student attendance and maintain accurate 
   records. 

  **Grading and Assessment:** Manage assignment evaluations and provide feedback 
    to students. 

  **Communication:** Communicate with staff, students, and HOD via announcements 
    and messages.
 
   **Class Management:** Tools for managing class schedules, room assignments, and 
     course materials. 

* **Common Needs:** All users (HODs, staff, students) require personal email and 
                password authentication to register and access the system.

## 2.3 Operating Environment 

The system will be web-based and accessible via modern web browsers on both desktop and 
mobile devices. It will utilize a database management system to store and retrieve data, ensuring data security and integrity. The system will be built using appropriate programming languages, frameworks, and technologies. 

## 2.4 Constraints 

* **Security and Privacy:** The system must meet strict security standards to protect 
     sensitive information through encryption, user authentication, and authorization. 

* **Scalability:** It should accommodate growing numbers of students, staff, and 
   departments without performance issues. 

* **Compatibility:** The system should be compatible with various web browsers and 
   devices for widespread accessibility.
 
* **Budget and Resources:** The development must stay within a predefined budget, which 
   could affect the scope and timeline.
 
* **User Training:** The system should be intuitive enough to minimize the need for 
    extensive user training.

## 2.5 Assumptions 

* **Hardware Infrastructure:** It is assumed that the institution will provide the 
  necessary hardware and network infrastructure. 

* **Internet Connectivity:** Users are expected to have reliable internet access. 

* **Data Accuracy:** It is assumed that the data entered the system is accurate and 
    regularly updated, with validation mechanisms in place to minimize errors. 

* **User Roles:** The system will primarily cater to three user roles: HD, students, and 
   staff. Additional roles are outside the current scope. 

* **Maintenance:** Routine maintenance and updates will be performed to ensure smooth 
  operation and address any bugs or security vulnerabilities.

# Chapter 3 

## 3.1 Functional Requirements

## HOD STORIES

1. **Administrator Login** As an administrator, I want to log in using my email and 
    password so that only authorized personnel can access my account and manage 
    administrative tasks securely.

   **Acceptance Criteria:** 

     =>The system prompts the administrator to enter a valid email and password. 

     =>If the credentials are correct, the administrator is granted access to the dashboard.

     =>If incorrect credentials are entered, the system displays an error message and 
     notifies the administrator without granting access. 

     =>The credentials must be authenticated securely with the database.

2. **Administrator Password Change** As an administrator, I want the ability to change my 
    password at any time to maintain account security and prevent unauthorized access. 

   **Acceptance Criteria:**

   =>Administrators can update their password from the profile section. 

   =>The system must prompt the administrator to confirm their old password before 
   entering a new one. 

   =>Password changes must be updated in the database, and a confirmation email or 
   notification is sent after a successful change. 

3. **Update Student Attendance** As an administrator, I want to manage student attendance 
    records to ensure all students have accurate and up-to-date information. 

  **Acceptance Criteria:**
  
    =>The system displays a list of students with their current attendance records.

    =>Administrators can manually update, correct, or modify attendance for specific 
    students. 
 
    =>Changes must be securely saved and reflected in the student’s profile.
  

4. **Enroll New Students** As an administrator, I want to enroll new students in courses so 
    that they can participate in their academic programs. 

   **Acceptance Criteria:**

     =>The system displays a list of available courses.

     =>Administrators can search for students and enroll them in selected courses.

     =>Enrollment records must be updated in real-time, and confirmation is sent to the 
    student. 

5. **Manage Staff** As an administrator, I want to manage staff information, including 
    adding, removing, or updating staff details to ensure smooth campus operations. 

  **Acceptance Criteria:**

     =>Administrators can view a list of current staff members. 

     =>The system allows the addition of new staff, updating details, or removing staff.

     =>Any changes must be reflected immediately in the staff database

6. **Leave of Absence Applications** As an administrator, I want to manage leave 
    applications submitted by students and staff so I can approve or deny requests 
    appropriately. 

   **Acceptance Criteria:** 

      =>The system provides access to a list of all pending leave applications. 

      =>Administrators can view each request’s details, including the reason and 
       duration. 
 
      =>Based on the information provided, requests can be approved or denied, with the 
       decision communicated to the applicant.

7. **Student Payment Management** As an administrator, I want to manage student payment 
   records to ensure payment statuses are accurate and students are informed of any 
   outstanding balances. 

  **Acceptance Criteria:** 

     =>The system displays a detailed record of each student’s payments, including 
     history and balances. 

     =>Administrators can update payment statuses, record new payments, and correct 
      discrepancies. 

   =>Changes must be reflected in real-time in the student’s financial profile, and 
    students should be notified of any updates. 


## USER STORIES

1. **User Login** As a user, I want to log in using my personal account and password so I can securely access my academic and financial information. 

  **Acceptance Criteria:**

     =>The system prompts the user to enter a valid email and password.

     =>Correct credentials allow access to the user’s dashboard. 

     =>Incorrect credentials result in an error message and a failed login notification. 

2. **User Password Change** As a user, I want to change my password whenever necessary to 
maintain the security of my account.
 
  **Acceptance Criteria:** 

   =>Users can update their password in their profile settings. 

   =>The system requires confirmation of the current password before setting a new 
   one. 

   =>A notification is sent after a successful password change. 

3. **Course Enrollment** As a user, I want to enroll in courses for the upcoming semester to stay on track with my academic plan.
 
  **Acceptance Criteria:** 

    =>Users can view available courses for the semester. 

    =>Course selection and scheduling can be updated in real-time. 

    =>Changes are reflected in the user’s course selection.
 
4. **Check Payment Dues** As a user, I want to view my outstanding dues to stay informed 
about my financial obligations and plan payments. 

  **Acceptance Criteria:** 

    =>The system provides a detailed breakdown of dues and payment history. 

    =>Users can view upcoming payments and pay online if available. 


5. **Check Attendance** As a user, I want to check my attendance record to track absences and avoid penalties. 

  **Acceptance Criteria:** 

   =>Users can view their attendance record for each course. 

   =>The system displays missed classes and consecutive absences.

## STAFF STORIES 

1. **Staff Login** As a staff member, I want to log in using my personal account and password to securely access my work-related information. 

  **Acceptance Criteria:** 

    =>Staff members must enter their email and password.

    =>Correct credentials allow access to the dashboard. 

    =>Notifications are sent in the event of failed login attempts.
 
2. **Apply for Leave** As a staff member, I want to apply for a leave of absence when 
necessary to manage work-life balance.
 
  **Acceptance Criteria:** 

    =>Staff can submit leave applications, specifying reasons and duration. 

    =>Administrators are notified, and the staff can withdraw or edit their request 
     before approval. 

3. **Take Student Attendance** As a staff member, I want to update student attendance 
records when the administrator is unavailable to keep class records accurate. 

  **Acceptance Criteria:** 

     =>Staff can access class attendance records and make updates. 

     =>Changes are saved and reflected in students

##  DASHBOARD 

1. **Head of Department (HOD)** 

     =>After login, the HOD sees a dashboard displaying the total number of students, 
      staff, courses, and subjects. 

     =>Options to add/view students, staff, courses, and subjects are available. -Sections 
      for recording and reviewing attendance for both students and staff. 

     =>Additional features include viewing feedback from staff and the option to log 
      out. 
2. **Student** 

    =>After login, students see a dashboard with sections for subjects, accounts, 
     holidays, departments, events, and library resources. 

    =>The dashboard includes sections for authentication, sports, hostels, and transport 
     routes. 

3. **Staff** 

    =>After login, staff see a dashboard with options for recording and updating 
    attendance, adding student results, applying for leave, providing feedback, and 
    logging out.

## 3.2 Non-Functional Requirements 

1. **Performance and Scalability**

     =>The application should handle a large number of concurrent users, ensuring fast 
      and responsive user interactions with page load times below 5-10 seconds. 

2. **Security and Data Protection** 

    =>Implement strong authentication and role-based access control (RBAC).

    =>Secure coding practices, regular security updates, and strict data access controls 
     must be enforced. 

    =>Establish clear privacy policies and back up data securely. 

3. **User Interface and Responsiveness** 

    =>The UI should be intuitive and user-friendly for all experience levels.

    =>The application must be responsive and adaptable to various devices and screen 
      sizes.