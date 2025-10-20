# SRS
# Software Requirements Specification <br>for <br>JatraShongi

**Prepared by**  
Md. Asifuzzaman Asif (2311175042)  
Moniruzzaman Mahadi (2231265042)  
Mir Mohammad Asif Abdullah (2233244642)  
Muhammad Azizul Islam (2013078042)  
Bibak Saha (2232957642)  

**Institution:** North South University  
**Course:** Software Engineering (CSE - 327)  
**Date:** 20/10/2025  

---

# Chapter 1 
## Introduction

At present, the transportation system in Dhaka city is extremely busy and often confusing for daily commuters. People frequently struggle to find accurate information about bus routes, fares, and travel times, which leads to wasted time, inconvenience, and sometimes getting overcharged. There is no centralized and reliable digital platform to help passengers plan their trips efficiently.  
To solve this problem, we are developing **“JatriShongi”**, a web-based application that allows users to find the most suitable bus routes within Dhaka city. The system will display bus routes between any two locations, including fare information, estimated time, and shortest path options. It will also include Bangla language support, bus rating features, and an emergency contact system for added safety.

---

### 1.1 Purpose

The purpose of this project is to develop a user-friendly, informative, and reliable bus route assistance web application named **“JatriShongi”**. It will allow users to:

- Search for bus routes from one point to another within Dhaka.  
- View fares for all stops to avoid scams or fare disputes.  
- Check estimated travel time and shortest route options (by distance, time, or fare).  
- Switch between Bangla and English for better accessibility.  
- Rate and review buses based on their experience.  
- Use an emergency button that sends their live location and bus details to pre-saved emergency contacts.

This project aims to make public transportation easier, safer, and more transparent for Dhaka residents, while also creating a platform that bus companies and service authorities can use to improve route planning and passenger experience.

---

### 1.2 Intended Audience

**Developers:**  
Developers can use this document to understand the functional and non-functional requirements of JatriShongi, the system structure, and the technologies to be used for implementation.

**Project Testers:**  
Testers can use this SRS to verify that the application’s features meet the specified requirements, such as correct route search, fare accuracy, and emergency functionalities.

**Transport Authorities / Stakeholders:**  
Authorities and stakeholders can use this document to analyze how the system can help improve passenger satisfaction and reduce miscommunication in fare and route systems.

**Marketing Team:**  
Marketing personnel can refer to this document to identify key features and user benefits for promoting the JatriShongi application to the target audience.

---

### 1.3 Intended Use

**For Users:**  
To find accurate and verified bus route information within Dhaka city, compare fares, and select the shortest or fastest travel option.

**For Developers:**  
To serve as a reference guide during development, ensuring that all features such as route search, fare comparison, and emergency contact are implemented according to the defined specifications.

**For Testers:**  
To assist in designing test cases for verifying route accuracy, emergency functionality, and system stability under various conditions.

**For Administrators / Bus Companies:**  
To manage and update bus route and fare information, respond to passenger reports, and analyze feedback for service improvement.

---

### 1.4 Product Scope

The **JatriShongi** application will be a web-based platform (accessible via browsers and mobile devices) built using **ReactJS**, **HTML**, **CSS (Tailwind)**, and **JavaScript**. It aims to provide users with a smooth, interactive interface to find public bus information in Dhaka.

#### Key Benefits:
- Users can easily find buses from their location to any destination inside Dhaka.  
- Users can view all stops and fares to prevent overcharging.  
- Users can check travel time and traffic updates.  
- Users can compare different route options based on distance, time, or fare.  
- Bangla language support will make the app accessible to a wider audience.  
- Users can rate and review buses, helping others choose better services.  
- An emergency contact system ensures quick help in dangerous or critical situations.  
- Advertisement revenue will help sustain the platform, while users can pay a small fee to remove ads.

#### Objectives:
- To make daily commuting within Dhaka more organized and predictable.  
- To increase transparency in public transport fares.  
- To improve passenger safety and satisfaction through community-driven feedback.

#### Goals:
- Ensure no passenger faces confusion or overcharging during travel.  
- Provide real-time, accurate travel data through a responsive and accessible web app.  
- Empower users to make better travel decisions with convenience and safety in mind.

---

### 1.5 Risk Definition

**Unstable Internet Connection:**  
Users may face delays or incomplete data loading if their connection is unstable.

**Heavy Server Load:**  
High user traffic during rush hours may cause slower performance or server lag.

**Data Accuracy Issues:**  
If bus route or fare data is not regularly updated, information may become outdated or misleading.

**User Privacy Risk:**  
Emergency contact or location-sharing features must be secured to prevent data misuse.

**Language Rendering Problems:**  
Improper font rendering may affect Bangla text display on certain devices or browsers.

---

# Chapter 2
## Overall Description

**JatraShongi** is a comprehensive React-based web application designed to simplify and modernize bus commuting in Dhaka city. It aims to solve everyday transportation problems like fare confusion, lack of route clarity, and traffic delays by providing users with a digital platform that displays bus routes, estimated travel times, fares, and live traffic updates.

The system combines real-time data, crowd-sourced feedback, and map-based visualization to give users a complete picture of their journey options. It ensures that commuters can make informed decisions about which bus to take, how much to pay, and which route will get them to their destination fastest. JatraShongi also includes safety features, such as emergency contact access, making it not only convenient but also reliable and secure.

---

### 2.1 User Classes and Characteristics

**User Types:**

#### • General User:
- Can use the app without logging in.  
- Can search for routes, check fares, and view the shortest paths.  
- Perfect for first-time users or those looking for quick information.  
- Can switch between English and Bangla for better accessibility.

#### • Registered User:
- Can use all general user features and some additional features such as:  
- Can create a personal account to save routes.  
- Can rate bus services and post reviews to help other users.  
- Has access to the emergency contact option and issue-reporting features.

#### • Admin:
- Has full access to manage and update the system database.  
- Can modify bus route data, fare information, and company details.  
- Handles user reports and monitors reviews to maintain quality.  
- Ensures that all information is accurate and up to date.

---

### 2.2 User Needs

Commuters in Dhaka face major challenges such as unreliable route information, overcharging, and confusing fare systems. To address these, **JatraShongi** focuses on essential user needs:

- Easy route search: Find bus routes between any two points in Dhaka.  
- Accurate fare information: View official fare charts to avoid overpayment.  
- Best travel options: Choose between shortest path, shortest time, or cheapest fare.  
- Language flexibility: Switch between Bangla and English seamlessly.  
- Emergency support: Quickly access police, fire service, and other emergency contacts.  
- User feedback: Submit reports or reviews to improve data accuracy and reliability.  
- Mobile-friendly: Use comfortably on both smartphones and computers.

---

### 2.3 Operating Environment

The system is designed to run smoothly across all modern devices and browsers. It ensures fast loading, clear visuals, and responsive layouts for accessibility.

- **Operating System:** Compatible with Windows, macOS, Linux, Android, and iOS (via browser).  
- **Frontend:** Built with React.js for interactivity and Tailwind CSS for styling.  
- **Backend:** Node.js / Express.js (for API and data processing, planned in future updates).  
- **Database:** MySQL (for structured storage) or Firebase (for real-time data sync).

---

### 2.4 Constraints

- Development time is limited to 2 months.  
- The system must be built with React.js and Tailwind CSS.  
- The platform must fully support Bangla and English.  
- It must be responsive and accessible on any screen size.  
- External APIs for live GPS or traffic data may be limited due to project scope.  
- Data entry and updates depend on available and verified bus route information.

---

### 2.5 Assumptions

- Users have an active internet connection.  
- Users are familiar with using mobile or web applications.  
- Devices used support GPS and modern web browsers.  
- The database will be maintained with updated and accurate route and fare information.  
- Future versions may include live bus tracking and real-time traffic integration through external APIs.

---

# Chapter 3
## Requirements

### 3.1 Functional Requirements

1. **As a user, I want to log in to my account**  
   so that I can access personalized features and save my search history.  

   **Confirmation:**  
   - User must register with name, email/phone, and password.  
   - System validates credentials before allowing login.  
   - Forgotten passwords can be recovered through email or SMS.  
   - User session remains active until logout.  

2. **As a user, I want to search for a bus route**  
   so that I can find available buses between my source and destination.  

   **Confirmation:**  
   - User enters pickup and destination locations.  
   - System displays available bus routes, route numbers, bus company names, and estimated travel details.  
   - Search results can be filtered by fare, time, or number of transfers.  

3. **As a user, I want to find the shortest path**  
   so that I can minimize my travel distance.  

   **Confirmation:**  
   - The system calculates all possible routes between source and destination.  
   - The shortest route (in kilometers) is displayed along with bus options.  
   - The map view visually highlights the route.  

4. **As a user, I want to find the shortest travel time**  
   so that I can reach my destination faster.  

   **Confirmation:**  
   - System calculates approximate travel time for all available routes based on real-time traffic data.  
   - The route with the minimum estimated travel time is displayed.  

5. **As a user, I want to find the route with the lowest fare**  
   so that I can choose an affordable bus service.  

   **Confirmation:**  
   - The system compares fares for all available buses.  
   - The lowest-fare option is displayed with fare breakdown (base fare, extra stops, etc.).  

6. **As a user, I want to check the official fare between two stops**  
   so that I can verify accurate fare information before traveling.  

   **Confirmation:**  
   - The system displays a fare chart showing stop-to-stop fare details.  
   - Users can view official fares for specific routes and compare them easily.  

7. **As a user, I want to check current traffic conditions**  
   so that I can plan my travel time effectively.  

   **Confirmation:**  
   - System displays live traffic information using color codes (green – clear, yellow – moderate, red – heavy).  
   - User can view congested routes or suggested alternatives.  

8. **As a user, I want to switch application language**  
   so that I can use the app in my preferred language (Bangla or English).  

   **Confirmation:**  
   - User can toggle language settings from the main menu.  
   - All interface labels, notifications, and instructions are translated automatically.  

9. **As a user, I want to see average rating of buses**  
   so that I can identify the best service provider.  

   **Confirmation:**  
   - The system displays the average user rating for each bus company (out of 5 stars).  
   - Number of total ratings is also shown beside the average score.  
   - Only registered users can rate buses after completing a journey.  

10. **As a user, I want to leave a review or comment**  
    so that I can share my experience and help others choose better routes.  

    **Confirmation:**  
    - User can type text-based reviews and optionally attach photos.  
    - Reviews are displayed under the bus route or company profile.  

11. **As a user, I want to use an emergency button**  
    so that I can send my live location in case of danger.  

    **Confirmation:**  
    - Pressing the emergency button immediately sends live GPS coordinates to emergency contacts and authorities (999).  
    - User receives a confirmation message after the alert is sent.  
    - Option to share with family or trusted contacts is available.  

12. **As a user, I want to view emergency contact numbers**  
    so that I can quickly contact authorities or bus companies.  

    **Confirmation:**  
    - System displays important emergency contacts including:  
      - National Emergency Service (999)  
      - Fire Service and Civil Defence  
      - Nearest bus company hotline  
    - Contacts are one-tap callable from the interface.  

13. **As an administrator, I want to manage bus route data and user activities**  
    so that the app information remains accurate and up-to-date.  

    **Confirmation:**  
    - Admin can add, edit, or remove bus routes.  
    - Admin can verify user-submitted route updates.  
    - Admin can block or warn users for abusive comments or false data.  

---

### 3.2 Non-Functional Requirements

**Performance Requirements:**  
- The system should respond to any query or map update within 3 seconds.  
- It must handle up to 10,000 concurrent users without performance degradation.  
- Real-time traffic data should refresh every 2 minutes.  

**Security Requirements:**  
- All user credentials must be securely stored using encryption.  
- Only verified users can post reviews or update route data.  
- Sensitive information such as live locations must be transmitted via secure HTTPS protocol.  

**Reliability Requirements:**  
- The app should maintain 99% uptime for critical functions like search and emergency services.  
- Data backup occurs automatically every 24 hours.  

**Usability Requirements:**  
- The interface must be intuitive and support both English and Bangla.  
- Maps and routes should be visually clear and accessible to users with minimal technical skills.  

**Error Handling:**  
- The app will show descriptive error messages for invalid searches or connection failures.  
- Unexpected system crashes will be logged for administrator review.  

**Safety Requirements:**  
- The emergency button must not cause false alerts; confirmation prompt should appear before activation.  
- Sending live location must comply with user privacy consent.  

---

# Appendix A
## Glossary

**SRS:** A Software Requirements Specification (SRS) is a document that describes the intended purpose, functionality, and behavior of a software system. It lays out functional and non-functional requirements, including use cases and user interactions necessary for successful implementation.
