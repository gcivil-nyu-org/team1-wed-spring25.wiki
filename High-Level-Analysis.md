# High-Level Context Diagram

![High-Level Context Diagram](https://github.com/gcivil-nyu-org/team1-wed-spring25/blob/main/images/High-Level%20Context%20Diagram.png)

---

# User Personas

| **Persona**          | **Description** | **Goals** | **Challenges** |
|----------------------|----------------|-----------|---------------|
| **Career Changer (Prospective Student)** | An adult living in NYC who wants to switch careers but lacks the necessary qualifications. | - Find relevant training courses.<br>- Access financial aid information.<br>- Register for courses.<br>- Read reviews and ratings from other students. | - Overwhelmed by scattered information.<br>- Confused about financial aid availability and course prerequisites.<br>- Needs a simple way to compare courses. |
| **Training Provider (School Representative)** | A representative from a vocational training provider who wants to list their courses on the platform to attract students. | - Easily post and update course offerings.<br>- Provide detailed, accurate course descriptions.<br>- Engage with prospective students through reviews and comments. | - Needs a platform where courses reach the right audience.<br>- Wants a simple way to update course details and respond to inquiries. |
| **Platform Administrator (Site Manager)** | The person who oversees the Vocational NYC platform, managing users and content to ensure everything runs smoothly. | - Ensure quality content by moderating reviews and course listings.<br>- Remove outdated or inappropriate content.<br>- Manage user accounts and handle support inquiries. | - Needs a tool to easily spot and remove problematic listings.<br>- Balances both content and user interactions.<br>- Ensures security and handles abusive users or spam. |

---

# Epics

## 1. Account Registration & Management

Creating and managing user accounts is crucial for both students and training providers. Users need a secure way to sign up, log in, and recover their accounts, while administrators must ensure the platform remains safe and accessible.

### **Career Changer (Prospective Student)**
For a Career Changer, the ability to register and manage an account is essential. They need to save course preferences, keep track of their learning journey, and recover access in case they forget their credentials.

- As a **Career Changer**, I want to create an account using my email, username, and password so that I can access my saved courses and preferences.
- As a **Career Changer**, I want to log into my account using my credentials so that I can manage my enrolled courses.
- As a **Career Changer**, I want to reset my password via email if I forget it so that I can regain access to my account.
- As a **Career Changer**, I want to update my profile with personal details and course preferences so that I receive relevant course recommendations.

### **Training Provider (School Representative)**
Training Providers need an account to manage their course listings and interact with prospective students. They require secure access and the ability to update their institution’s profile.

- As a **Training Provider**, I want to sign up with a business email and password so that I can list and manage my courses on the platform.
- As a **Training Provider**, I want to log into my account securely so that I can update course details and respond to student inquiries.
- As a **Training Provider**, I want to reset my password if I forget it so that I can regain access to my courses.
- As a **Training Provider**, I want to update my institution’s profile, including contact information, so that students can reach me easily.

### **Platform Administrator (Site Manager)**
Administrators oversee the platform's security and content quality. They need control over user accounts to prevent fraudulent activities and manage reported issues.

- As a **Platform Administrator**, I want to review and approve new accounts so that I can ensure only legitimate users access the platform.
- As a **Platform Administrator**, I want to deactivate accounts that violate policies so that I can maintain a safe and trustworthy environment.
- As a **Platform Administrator**, I want to reset user passwords upon request so that I can assist users who have trouble accessing their accounts.
- As a **Platform Administrator**, I want to manage user permissions so that I can control access to specific features for different roles.

## 2. Course Discovery & Filtering

Users need an efficient way to find vocational training that suits their needs. The platform should offer robust search and filtering options, helping students narrow down their choices based on financial aid, location, and reviews.

### **Career Changer (Prospective Student)**
Career Changers often struggle to find the right vocational training due to scattered information. They need a centralized way to search, filter, and compare courses.

- As a **Career Changer**, I want to search for courses by keyword, category, and location so that I can find relevant training opportunities quickly.
- As a **Career Changer**, I want to filter courses by financial aid availability, duration, and cost so that I can choose options that fit my budget and schedule.
- As a **Career Changer**, I want to view a map of course locations so that I can identify nearby training centers.
- As a **Career Changer**, I want to bookmark courses I am interested in so that I can review them later before making a decision.

### **Training Provider (School Representative)**
Training Providers want their courses to be visible and discoverable. They need to ensure that students can easily find and engage with their offerings.

- As a **Training Provider**, I want my courses to appear in relevant search results so that I can attract the right students.
- As a **Training Provider**, I want to categorize my courses with appropriate tags so that students can easily find them through filters.
- As a **Training Provider**, I want to see analytics on how many users have viewed or bookmarked my course so that I can assess demand.

### **Platform Administrator (Site Manager)**
Administrators ensure that the course search system remains effective and that misleading information is minimized.

- As a **Platform Administrator**, I want to moderate course descriptions so that students receive accurate and high-quality information.
- As a **Platform Administrator**, I want to remove outdated or fraudulent courses so that the platform remains trustworthy.
- As a **Platform Administrator**, I want to adjust the search algorithm if necessary so that the most relevant courses appear first.

## 3. Course Listings & Management

### **Career Changer (Prospective Student)**
Students rely on up-to-date information when choosing a course. They need to trust that the listings they see reflect actual course availability.

- As a **Career Changer**, I want to view detailed course descriptions so that I can understand what the course covers before enrolling.
- As a **Career Changer**, I want to see the most recently updated courses so that I know I am looking at the latest opportunities.
- As a **Career Changer**, I want to receive notifications when a bookmarked course changes so that I stay informed.

### **Training Provider (School Representative)**
Training Providers need an efficient way to post, update, and remove courses while ensuring that students get accurate and up-to-date information.

- As a **Training Provider**, I want to post a new course with details like name, description, price, duration, and location so that students can find and enroll in it.
- As a **Training Provider**, I want to edit course details if information changes so that students always see the most accurate data.
- As a **Training Provider**, I want to remove outdated or canceled courses so that my offerings remain relevant.
- As a **Training Provider**, I want to manage course availability (e.g., hide a course when full) so that students only see open opportunities.

### **Platform Administrator (Site Manager)**
Administrators oversee course listings to ensure credibility and accuracy.

- As a **Platform Administrator**, I want to approve or reject new course listings so that the platform maintains high-quality offerings.
- As a **Platform Administrator**, I want to investigate and remove courses flagged as misleading so that students are not misled.
- As a **Platform Administrator**, I want to ensure that Training Providers follow guidelines when posting courses so that listings remain consistent.

## 4. Course Reviews & Ratings

Reviews and ratings provide essential insights into course quality and usefulness.

### **Career Changer (Prospective Student)**
Students should be able to leave feedback on courses they have taken, helping future students make informed decisions.

- As a **Career Changer**, I want to leave a review after completing a course so that I can share my experience with others.
- As a **Career Changer**, I want to rate a course based on quality, affordability, and usefulness so that future students can evaluate their options.
- As a **Career Changer**, I want to edit or delete my previous reviews so that I can update my feedback if needed.

### **Training Provider (School Representative)**
Training Providers can benefit from student feedback, using reviews to improve their offerings.

- As a **Training Provider**, I want to respond to student reviews so that I can address concerns and build trust.
- As a **Training Provider**, I want to highlight positive reviews on my course page so that I can attract more students.

### **Platform Administrator (Site Manager)**
Administrators need to moderate reviews to prevent spam and misinformation.

- As a **Platform Administrator**, I want to flag and remove inappropriate reviews so that the feedback remains constructive.
- As a **Platform Administrator**, I want to prevent fake reviews so that course ratings remain authentic.

## 5. Messaging & Communication

Effective communication between students and training providers is essential for clarifying course details, answering questions, and improving engagement. The platform should support direct messaging and a community forum for discussions.

### **Career Changer (Prospective Student)**
Students often have questions about courses, instructors, and financial aid. A messaging system allows them to get answers directly from training providers or fellow students.

- As a **Career Changer**, I want to send direct messages to a Training Provider so that I can ask specific questions about a course.
- As a **Career Changer**, I want to receive responses from Training Providers so that I can make informed enrollment decisions.
- As a **Career Changer**, I want to participate in a community forum so that I can ask general questions and receive insights from other students.
- As a **Career Changer**, I want to receive notifications when I get a reply so that I don’t miss important responses.

### **Training Provider (School Representative)**
Training Providers need to communicate with potential students to clarify course details, answer inquiries, and provide additional resources.

- As a **Training Provider**, I want to receive messages from prospective students so that I can answer their questions and encourage enrollment.
- As a **Training Provider**, I want to manage message notifications so that I can respond promptly to student inquiries.
- As a **Training Provider**, I want to participate in forum discussions so that I can provide expert insights on vocational training.

### **Platform Administrator (Site Manager)**
Administrators must ensure that the messaging system remains safe, preventing spam, harassment, or inappropriate content.

- As a **Platform Administrator**, I want to moderate messages so that I can prevent spam or abusive content.
- As a **Platform Administrator**, I want to allow users to report inappropriate messages so that I can take action against violations.
- As a **Platform Administrator**, I want to monitor community forum discussions so that I can ensure conversations remain respectful and helpful.

## 6. Platform Moderation & User Management

To maintain a high-quality and trustworthy platform, administrators must have tools to moderate content, manage users, and enforce platform policies.

### **Career Changer (Prospective Student)**
Students rely on an organized, scam-free platform for course searches and reviews. They should be able to report inappropriate content.

- As a **Career Changer**, I want to report misleading course listings so that I can help prevent scams.
- As a **Career Changer**, I want to flag inappropriate reviews so that fake or offensive content does not affect course ratings.
- As a **Career Changer**, I want to report users who send spam messages so that I don’t receive unwanted solicitations.

### **Training Provider (School Representative)**
Training Providers need a fair and controlled environment where their courses are represented accurately, and their reputation is protected from false reviews.

- As a **Training Provider**, I want to report fake reviews on my courses so that my ratings remain fair.
- As a **Training Provider**, I want to request the removal of misleading course listings so that I can prevent competitors from spreading false information.
- As a **Training Provider**, I want to ensure that only verified institutions can post courses so that students trust the platform.

### **Platform Administrator (Site Manager)**
Administrators oversee user activity and content quality, ensuring that the platform remains a trusted resource.

- As a **Platform Administrator**, I want to review and approve course listings so that I can ensure only legitimate training providers post courses.
- As a **Platform Administrator**, I want to deactivate accounts that repeatedly post spam or false information so that I can protect users from scams.
- As a **Platform Administrator**, I want to track reports of inappropriate content so that I can take action against violations.
- As a **Platform Administrator**, I want to pin official platform guidelines to the forum so that users understand the rules and expectations.