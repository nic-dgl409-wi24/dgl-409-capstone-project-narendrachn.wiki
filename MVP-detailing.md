# MVP Detailed Description

## Project Overview:

The goal of the capstone project is to create the "Driver Connect" smartphone application, which will facilitate coordination and communication between delivery drivers, dispatchers, and perhaps clients. The app's target market consists of delivery firms, courier services, and companies that handle deliveries. The key problem it tries to address is the inefficiency and lack of real-time communication in traditional delivery procedures, resulting in delays, missing deliveries, and poor customer experience. The Driver Connect app aims to simplify delivery operations, boost efficiency, and increase overall customer happiness by giving drivers a single platform to accept orders, update statuses, and interact with dispatchers and customers.

## User Stories:

1. **As a delivery driver**, I want to receive real-time notifications for real-time traffic that can change my planning and routing and save time.
2. **As a dispatcher**, I want to communicate with delivery drivers through in-app messaging or calls to provide updates, instructions, or any issues that may arise during the delivery process.
3. **As a delivery driver**, I want to get the best route to deliver my packages and save my money and time.
4. **As a delivery driver**, I want to check the local spare parts locations that I can drive and shop for my needs as my vehicle wants.
5. **As a delivery driver**, I want to know the garages or repair shops near me so I can go and quickly fix the small problems with the car.

## Features Prioritization

### Must-Haves (M):
- Real-time traffic notifications for delivery drivers: This feature is crucial for optimizing routing and planning, ensuring timely deliveries, and enhancing driver productivity.

### Should-Haves (S):
- Best route optimization for delivery drivers: While beneficial for saving time and money, could enhance the app's value proposition and user experience., providing updates, and addressing issues during the delivery process.

### Could-Haves (C): 
- In-app communication between dispatchers and delivery drivers: While not as critical as real-time traffic notifications, this feature is important for facilitating smooth communication.

### Won't-Haves (W): 
- Local spare parts and repair shop locations: While convenient for delivery drivers, this feature is not directly related to the core functionality of the delivery app and can be considered for future iterations or expansions of the app.

## Tech Stack

- HTML, CSS: These used to design my front-end with attractive design, where users can interact with the web-app and can navigate through the app.
- JavaScript: JS for linking APIs that I am using to integrate into the web application like maps API, Push notification API, and offers dynamic content on the website.
- PHP: It is used for routing the database to the actual site and makes it work for some dynamic edits.
- MySQL: MySQL is used for storing the user registration data and retrieving the data from the database, also stores the maps data and related data to the store.
- APIs: In this project, I am using push notification API and OpenStreetMap’s API.

## Developmental Timelines:

- **Project proposal jan-22,2024**: Presenting project details for review and acceptance.
- **Developing MVP 5-feb-2024**: MVP presentation and model for developing MVP and optimization.
- **Complete MVP 13-feb-2024**: Complete Basic functionality of MVP that is going to showcase for a client or team lead.
- **Features and testing 4-Mar-2024**: After MVP start working on remaining features and make it functional.
- **Case study 25-Mar-2024**: While in case study, it is important to document every detail like the process where we have started and it has gone throughout the process of development of web-app final implementation to functionality including every detail.
- **Project revision 1-apr-2024**: Final project revision and submission for the client and deployment also done after this.

## Challenges and Risks

### Real-Time Traffic Integration:

**Challenge:** It could be difficult to integrate real-time traffic data into the app without integrating with third-party APIs. It can be challenging to guarantee traffic information's dependability and accuracy.

**Solution:** Begin by investigating and shortlisting trustworthy traffic data suppliers with solid APIs. Test the traffic data thoroughly to ensure that it is accurate, and then put error-handling procedures in place to deal with any discrepancies or delays in data delivery.

### In-App Communication Feature:

**Challenge:** Complex functionality and real-time updates may be needed to implement robust in-app communication features (such as messaging and calls) between dispatchers and delivery drivers.

**Solution:** For the purpose of implementing messaging and call features, use libraries and established communication protocols. Set the most important features for the MVP first, then progressively add more as you see fit, considering user input and usage trends.

### Route Optimization Algorithms:

**Challenge:** It can be computationally demanding and require sophisticated algorithms to develop effective route optimization algorithms that recommend the best routes for delivery drivers.

**Solution:** To expedite route planning and optimization, make use of already-existing routing and optimization libraries or APIs (e.g., Google Maps API, OR-Tools). First, concentrate on putting basic optimization algorithms into practice, then gradually improve them based on user feedback and performance.

### Third-Party API Reliability:

**Risk:** Reliance on external APIs (such as traffic information and mapping services) increases the possibility of service interruptions, modifications to API features, or service termination.

**Solution:** Select trustworthy, long-standing API providers that have a solid reputation for dependability and durability. Keep lines of communication open with API providers so you are aware of any updates or changes. In the event that an API fails, put fallback procedures or other solutions in place to minimize disruptions.

## Visual Model

### Data Model

#### Entity:

- **User:** UserID, UserName, UserType, Email, Phone, Password.
- **Route:** DriverID, orderID, Distance, Estimatedtime, TrafficAlert,
- **Communication:** Message, Timestamp.
- **Location:** Name, Latitude, Longitude, Type.

#### Relationship:

