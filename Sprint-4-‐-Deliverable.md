### Resume

This wiki serves as a central repository for all technical documentation related to the Curi project. Here you'll find detailed information on implemented features, user stories addressed (represented by BQs), collected data, and various technical strategies employed throughout the development process.

The wiki is organized by sprint, providing a clear view of progress made during each development cycle. Additionally, sections dedicated to value proposition, revenue model and micro-optimization strategies offer valuable insights into the project's goals and technical considerations. This collects all the development process of the project through the Mobile Apps Development course.

___
### Implemented Features

The following section comprenhends the view and explanation of the different features implemented throught each sprint of the course. In it, we will find the general description and app visualization that will help the reader to understand the implementation, and the ehaviour, of the features.

#### Sprint 2
1. User authentication with Firebase authentication

2. Update profile picture using camera

3. Profile management

4. See associated courses

5. Filter by course


#### Sprint 3



#### Sprint 4

### Implemented BQs

Business Questions (BQs) play a crucial role in app development. By clearly defining BQs, developers can design solutions that directly address the core business needs. We have outlined various BQs, along with detailed descriptions and visualizations of their implemented solutions.

#### Sprint 2
| Question | Type | Explanation | Visualization | 
| :---:   |  :---: | :---:            | :---: | 
| Which hour is the most scheduled?  |  3  | We are evaluating the critical time of the day in which the app is being used the most by analyzing the main feature. It let us see the need of scalability |  |
| Which filter is the most used for searching for tutors?  |  3  | We are analyzing how useful this feature is in order to improve/modify it so we can improve UX |  |
| What is the most scheduled tutorship of the month?  |  4  | With this data we can build information about what students are looking for in a certain period of the semester, so we can identify patterns and take advantage from this info |  |

#### Sprint 3
| Question | Type | Explanation | Visualization | 
| :---:   |  :---: | :---:            | :---: | 
| What is the mean of clicks a person does to enroll as a tutor?  |  2  | To let the person know how long the process to enrol as a tutor is, the App shows how many steps are left till the process completition | <img src="https://github.com/Curi-Grupo24/ISIS3510_202410_Team24/assets/69730537/6fe82d6e-c115-48a1-909c-d318d977feb2" width="100"> | <img src="https://github.com/Curi-Grupo24/ISIS3510_202410_Team24/assets/69730537/a4af8503-e9b6-4274-98dc-8a4f0d1c4593" width="100"> |
| Was my class added to my classes list after adding it? |  2  | Focused on the daily usage of the App, the question let us provide the user appropriate fixes on bugs on the add class feature | <img src="https://github.com/Curi-Grupo24/ISIS3510_202410_Team24/assets/69730537/cbde13e3-d519-41df-9ba8-fd2ab81e822a" width="100"><img src="https://github.com/Curi-Grupo24/ISIS3510_202410_Team24/assets/69730537/63c83b49-7140-4716-bc61-f5663124e0ea" width="100"><img src="https://github.com/Curi-Grupo24/ISIS3510_202410_Team24/assets/69730537/fe9d77a4-163b-4cc2-9991-95853f46aa2c" width="100"> |
|was my application as tutor sended after applying as tutor?|  2  | The validation process takes part away from the users view, the App displays the confirmation of the users application, also if afterwards the user wants to access the class, then he will see a View that warnings he to wait until the moment of acceptance. | <img src="https://github.com/Curi-Grupo24/ISIS3510_202410_Team24/assets/69730537/ae988138-7eb3-470f-a7de-e30cc26f19b1" width="150"> <img src="https://github.com/Curi-Grupo24/ISIS3510_202410_Team24/assets/53884974/ef0bd252-626a-4b63-a1f2-418b812a2252" width="150">|
| Is there any tutor that has rating above 4.0 on the class I want? |  2  | Each tutor has a rating based on his/her tutorships. When the profile of the tutor is visited, this rating is shared to the viwer | ![TutorRating](https://github.com/Curi-Grupo24/ISIS3510_202410_Team24/assets/69730537/d749b5d3-d871-41b1-95ac-290ebb4f6a02) |
| What is the percentage of sessions taken that have not presented errors in the last week? | 1 | We need to be aware of the crashes the App presents, that is the reason we implemented Firebase Crashlytics to visualize the percentaje of sessions that has crashed per week | ![image](https://github.com/Curi-Grupo24/ISIS3510_202410_Team24/assets/69730537/5869536c-c00e-46b8-8551-8e13033c2f8f) |
| Event with the highest number of users who have done it | 3 | An important part of how the users see our App is the way the main features are being used. We need to understand what are the priorities and what kind of features the clients are using the most to provide a better service out of this events (features) | ![image](https://github.com/Curi-Grupo24/ISIS3510_202410_Team24/assets/69730537/1f3eb9c5-5b5f-4dac-a493-8d1c28d18853) |
| What devices is the App running from?  | 4 | Fragmentation is relevant for the App to get into a wide market. We use Firebase Analytics to get this information so we can provide support to a different Android OS versions | ![image](https://github.com/Curi-Grupo24/ISIS3510_202410_Team24/assets/69730537/341a56b2-4575-4242-b443-ffaff605cf30) |
| Is there a way to ensure that I wont miss my appointment? | 2 | Users are the center of the project, we want to ensure they are having the best results with their investments. The App notifies when the meeting is 10 minutes left so the user will not loose it | ![WhatsApp Image 2024-04-26 at 11 53 24 PM](https://github.com/Curi-Grupo24/ISIS3510_202410_Team24/assets/53884974/75f19f89-6486-47cb-ae9d-ca2f09a59582) |
#### Sprint 4

### Collected data

The application generates data from various features. Utilizing Firebase services like Firestore, Firebase Analytics, and Firebase Crashlytics, the development process has collected a diverse range of data. This data is then transformed into actionable insights through a data pipeline, ultimately serving the app's functionalities.

#### Sprint 2
#### Sprint 3
#### Sprint 4

### Eventual Connectivity Strategies

Mobile applications often operate in environments with varying connectivity levels. To ensure a seamless user experience, developers must consider strategies for eventual consistency, where data updates might not be immediately reflected across all devices. This section explores the approaches taken in this project to handle eventual connectivity and maintain data integrity.

#### Sprint 2
#### Sprint 3
#### Sprint 4

### Local Storage Strategies

Local storage provides a mechanism for apps to persist data on the user's device. This section details the strategies employed in this project to leverage local storage for functionalities like caching frequently accessed data or maintaining user preferences even when offline. We'll explore the choices made regarding data types suitable for local storage and how these strategies enhance the app's performance and usability.

#### Sprint 2
#### Sprint 3
#### Sprint 4

### Multi-threading Strategies

To achieve responsiveness and efficient background processing, this section explores the async programming techniques used in the Flutter project. We'll delve into how the app utilizes asynchronous methods to handle long-running or CPU-intensive tasks without hindering the user interface's fluidity. We'll also discuss any mechanisms used to manage concurrency and ensure data consistency when multiple asynchronous operations access shared resources.

#### Sprint 2
#### Sprint 3
#### Sprint 4


### Caching Strategies

To optimize performance and minimize network traffic, this section explores the caching strategies employed. We'll delve into the techniques used to store frequently accessed data locally, potentially leveraging caching libraries or frameworks. We'll discuss the chosen caching policies, such as least recently used (LRU) or time-based expiration, to determine which data is cached and for how long. Additionally, we'll explore the mechanisms used to invalidate cached data to ensure it remains current.

#### Sprint 2
#### Sprint 3
#### Sprint 4

### Micro-Optimization Strategies

Optimizing app performance is an ongoing process. This section details the micro-optimization strategies implemented in this project. We'll explore the techniques used to identify performance bottlenecks and improve efficiency. This might include optimizing code for specific use cases, reducing memory usage, or leveraging efficient data structures. The section will showcase the results of these optimizations, highlighting the improvements in performance metrics like speed and resource consumption.

#### Performance analysis pre micro-optimizations, Profiling tool
#### Micro-optimization design
#### Implementation
#### First Strategy
#### Second Strategy
#### Performance analysis post micro-optimizations, Profiling tool

### Value Proposition



### Proposed revenue model


___
### Ethics video