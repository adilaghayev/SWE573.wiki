# 1. Introduction
## 1.1 Purpose of Document
This is a Requirements Specification document for a new Community Sharing and Recommendation platform. The document contains functional and non-functional requirements along with the diagrams and models. This document is intended to direct the design and implementation of the platform.
# 2. Functional Requirements
## 2.1 High Priority
1. The system shall allow users to register with their username and password and obtain a unique user ID.
2. The system shall let the user post and link objects in his writing.
3. The system shall identify the objects of posts and link them with the database by either adding them or connecting them to the existing entries. This will be achieved by adding tags to database entries and looking for these tags in posts.
4. The system shall generate a recommendation list unique to every user by using their history of posts and views.
## 2.2 Medium Priority
1. The system shall automatically identify the current trends in discussions and posts on the platform.
2. The system shall automatically add entries to the database upon new object appearance in the posts and record its specifications.
3. The system shall organize the database autonomously by objects and sub-objects for easy of searching and parsing information.
4. The system shall monitor users' credibility and assign quantitative specification to monitor what gets stored in the database and what to discard.
## 2.3 Low Priority
1. the system shall have two step verification on login for additional security measures.
2. The system shall be able to link users' other accounts such as: Reddit, Google, Facebook, etc. to collect relevant data and to create a more accurate user profile and a recommendation list.
3. The system shall be able to accurately translate database entries to make it available in as many languages as possible. This might be achieved by using WikiData as its entries are usually multilingual.
# 3. Non-Functional ReQuirements
## 3.1 Reliability
- The system shall be operational 95% of the time.
- Downtime after a failure shall not be more than 30 minutes.
## 3.2 Usability
- Users should be able to use the system in the matter of minutes of their first registration and the system shall have a very paced learning curve.
- The interface should be user-friendly.
## 3.3 Performance
- The system should be capable to support two times as many as its current daily users and traffic.
- The average time to post or view an entry should not exceed 10 seconds on 2G networks (EDGE/EDGE+).
## 3.4 Security
- The security standards should be kept relevant and users should be encouraged to strengthen their security if the need be.
## 3.5 Supportability
- The system should be fairly easy to maintain and be improved by developers working on the system currently and the ones working on it in the future.
- The system should available on all relevant platforms such as the range of internet browsers, operating systems and mobile devices. To quantify, no less than 95% of current world internet users should be able to access the system.
# 4 Mock-up graphics
## 4.1 Home Page
[[https://github.com/adilaghayev/SWE573/blob/master/Models/HomePage.jpg]]
## 4.2 Moderator New Community Post
[[https://github.com/adilaghayev/SWE573/blob/master/Models/ModeratorNewComPost.jpg]]
## 4.3 New User Post
[[https://github.com/adilaghayev/SWE573/blob/master/Models/UserNewPost.jpg]]
# 5 UML Sequence Diagrams
## 5.1 Registration diagram
[[https://github.com/adilaghayev/SWE573/blob/master/Models/UMLSequenceReg.jpg]]
# 6 UML Class Diagram
[[https://github.com/adilaghayev/SWE573/blob/master/Models/classdiagram.jpg]]