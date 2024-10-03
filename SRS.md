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

     User Profiles: Allows users to create and manage their profiles, including 
       personal information and preferences. 

**Benefits:**

The **"Student Management System"** offers numerous advantages, such as: 

   **Efficiency:** Reduces manual administrative tasks, improving overall productivity. 
   **Accuracy:** Centralized data management minimizes errors, ensuring accurate record
   keeping. 
   **Communication:** Enhanced communication tools improve interactions between users. 
   **Convenience:** Students can access academic information and submit assignments 
     online. 
   **Transparency:** Users can easily track student progress, attendance, and 
     performance. 
   **Compliance:** The system adheres to data protection and privacy regulations.
 
By addressing the unique needs of HODs, students, and staff, this system provides an integrated platform that promotes efficiency, organization, and improved academic management within educational institutions. 
  