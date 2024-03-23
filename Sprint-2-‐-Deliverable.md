## Introduction

We are at the outset of our mobile app implementation journey. Building upon the outcomes of Sprint 1, we are excited to share our progress in Sprint 2. Guided by the principles of design thinking, we have solidified our vision and objectives. In this Sprint, we unveil our decisions regarding architectural design and patterns, as well as our strategy for implementing the Analytics Engine. These choices lay the foundation for our features, including context-aware features and smart features, that uses some external services to provide authentication and let us respond some of our business questiosn.

## Business questions (BQs).

We selected some business questions formulated on Sprint 1. As we are using Flutter for our mobile App, and Firebase as an external service (Authentification), we saw an opportunity to use Firebase Analytics, that actually runs Google Analytics, as our pipeline letting us to have the data management and ETL in a single resource. So one, we think using crshlytics in the following Sprints would let us to have analytics over telemetry as well.

![RT Analytics](https://github.com/Curi-Grupo24/ISIS3510_202410_Team24/assets/69730537/384fd9eb-3022-43ec-97d1-f3b4ddd31057)

### Selected Business Questions:

1. Which hour is the most scheduled? (Type 3)
* Reason: We are evaluating the critical time of the day in which the app is being used the most by analyzing the main feature. It let us see the need of scalability.

2. Which filter is the most used for searching for tutors? (Type 3)
* Reason: We are analyzing how useful this feature is in order to improve/modify it so we can improve UX.

3. What is the most scheduled tutorship of the month? (Type 4)
* Reason: With this data we can build information about what students are looking for in a certain period of the semester, so we can identify patterns and take advantage from this info.


## Analytics pipeline (AP)

The Analitics pipeline gets the information from a Firestore database (NoSQL) and uses the Google Analytics functionalities to display concretized information using Firebase Dashboards.

![Analytics Pipeline Diagram](https://github.com/Curi-Grupo24/ISIS3510_202410_Team24/assets/69730537/10e6588a-9dc0-41f3-916e-52c724ef1e0d)

Describe and deliver a diagram of your design of your analytics stack/pipeline. (This is evaluated in the Wiki)

## Architectural design (AD)

You should provide a complete architecture design that shows us the Architecture design, architecture, and design patterns and tactics that you are going to use. To show these architecture design choices use as many diagrams as needed. Remember that all the artifacts should have a rationale that helps the reader understand the diagram. A diagram without rationale will not be valid. (This is evaluated in the Wiki)

## List of implemented features (IF)

List all the features implemented in this sprint. (This is evaluated in the Wiki)
Note 1: “You have to do this in order to enable the presentation of the Viva-Voce.”

You must be able to present and justify all the implemented features. (This is evaluated in the Viva-Voce) You should at least implement per platform:
a. 1 functionality that uses at least one sensor in the phone.
b. 1 functionality that answers type 2 questions.
c. 1 functionality that is context aware.
d. 1 functionality that is considered smart features.
e. 1 functionality that allows users authentication.
f. 1 functionality that uses external services. (One functionality different form
authentication should be connected to the backend).

## Ethics video

https://youtu.be/L_yLV1z9qlY