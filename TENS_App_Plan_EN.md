# TENS Device Loan Management Application Plan for Birthing Mothers

## 1. Introduction
This application is designed to manage the process of lending TENS devices to birthing mothers, track device locations, their maintenance status, and document user actions within the system.

## 2. Entities

### A. Users
System users (e.g., management/administration staff).
*   **User ID**: Unique identifier.
*   **Username**: Name for identification.
*   **Full Name**: First and last name.
*   **Role**: (e.g., Administrator, Loan Officer).
*   **Password**: Encrypted.
*   **Creation Date**.
*   **Last Updated Date**.

### B. Devices
TENS devices available for loan.
*   **Device ID**: Unique identifier (e.g., serial number).
*   **Model**: Device model.
*   **Status**: (e.g., Available, Loaned, In Repair, Lost).
*   **Current Location**: (e.g., In storage, With birthing mother X, In repair).
*   **Purchase Date**.
*   **Notes**: Any additional relevant information.

### C. Birthing Mothers
Details of birthing mothers requesting to borrow a device.
*   **Mother ID**: Unique identifier.
*   **Full Name**: First and last name.
*   **Phone Number**.
*   **Address**.
*   **Expected Delivery Date (EDD)**.
*   **Notes**: Additional information.

### D. Loans
Documentation of every device loan to a birthing mother.
*   **Loan ID**: Unique identifier.
*   **Device ID**: Link to the loaned device.
*   **Mother ID**: Link to the birthing mother who borrowed.
*   **Loan Date**.
*   **Expected Return Date**: Can be derived from EDD + standard loan period.
*   **Actual Return Date**.
*   **Loan Status**: (e.g., Active, Completed, Overdue).
*   **Lending User ID**: Link to the user who performed the loan.
*   **Returning User ID**: Link to the user who received the return.
*   **Notes**: Device condition upon loan/return.

### E. Activity Log
Documentation of every action performed in the system.
*   **Activity ID**: Unique identifier.
*   **User ID**: Link to the user who performed the action.
*   **Timestamp**.
*   **Activity Type**: (e.g., Loan, Return, Device Update, Mother Update, Maintenance).
*   **Description**: Details of the action (e.g., "Device X loaned to Mother Y", "Device Z status updated to 'In Repair'").
*   **Related Entity ID**: (e.g., Device ID, Mother ID, Loan ID).

### F. Device Maintenance
Documentation of maintenance actions for each device.
*   **Maintenance ID**: Unique identifier.
*   **Device ID**: Link to the device that underwent maintenance.
*   **Maintenance Date**.
*   **Maintenance Type**: (e.g., Functionality check, Sticker refill, Battery replacement, Repair).
*   **Description**: Details of what was performed.
*   **Performing User ID**: Link to the user who performed the maintenance.
*   **Cost**: (Optional).
*   **Notes**.

## 3. Relationships Between Entities
*   **Users <-> Loans**: A user performs a loan/return.
*   **Devices <-> Loans**: A device is loaned.
*   **Birthing Mothers <-> Loans**: A birthing mother borrows a device.
*   **Devices <-> Maintenance**: A device undergoes maintenance.
*   **Users <-> Maintenance**: A user performs maintenance.
*   **All Entities <-> Activity Log**: Every action on an entity is logged in the activity log.

## 4. Screens/Views

### A. Device Status Screen
Displays a list of all devices with their current status and location.
*   **Device List**: Table with columns:
    *   Device ID
    *   Model
    *   Status (Available, Loaned, In Repair, etc.)
    *   Current Location (In storage, With birthing mother X, In repair)
    *   Last Maintenance Date
    *   Actions (e.g., View Details, Update Status, Loan)
*   **Filters and Search**: By status, model, device ID.
*   **Colors/Icons**: For quick status identification (e.g., green for available, red for loaned/in repair).

### B. Device Details / Device History Screen
Displays all details about a specific device, including its loan and maintenance history.
*   **Device Details**:
    *   Device ID, Model, Purchase Date, Current Status, Current Location.
*   **Loan History**: Chronological list of all loans for the device:
    *   Loan Date, Birthing Mother, Actual/Expected Return Date, Loan Status, Lending/Returning User.
*   **Maintenance History**: Chronological list of all maintenance actions:
    *   Maintenance Date, Maintenance Type, Description, Performing User.
*   **Related Activity Log**: Display relevant actions from the activity log.

### C. Birthing Mothers Management Screen
*   **Birthing Mothers List**: Table with columns: Name, Phone, EDD, Current Loan Status.
*   **Filters and Search**.
*   **Actions**: Add Mother, Edit Mother, View Previous Loans.

### D. New Loan Screen
*   **Select Birthing Mother**: Search and select from existing birthing mothers or create a new one.
*   **Select Device**: Display available devices for selection.
*   **Loan Date**.
*   **Expected Return Date**.
*   **Confirm Loan**.

### E. Device Return Screen
*   **Select Active Loan**: Search and select by birthing mother or device.
*   **Actual Return Date**.
*   **Device Condition on Return**.
*   **Confirm Return**.

### F. Maintenance Management Screen
*   **Add Maintenance Action**:
    *   Select Device.
    *   Maintenance Date.
    *   Maintenance Type (Functionality check, Sticker refill, Battery replacement, Repair).
    *   Description.
    *   Performing User.
*   **View General Maintenance History**: List of all maintenance actions performed.

### G. User Management Screen (Admin Only)
*   **User List**.
*   **Add/Edit/Delete Users**.
*   **Role Management**.

### H. Activity Log Screen
*   **Display all actions performed in the system**:
    *   Date and Time, User, Activity Type, Description.
*   **Filters and Search**: By date, user, activity type.

## 5. Tracking User Actions
Every critical action in the system (loan, return, device status update, birthing mother details update, maintenance performance) will be documented in the Activity Log, including the ID of the user who performed the action, date and time, and a description of the action.

## 6. Tracking Device Maintenance
For each device, its maintenance history will be documented in the "Device Maintenance" entity. This will allow:
*   Knowing the last functionality check date.
*   Documenting sticker refills and battery replacements.
*   Generating reports on devices requiring upcoming or periodic maintenance.
*   Updating the device status to "In Repair" or "Functional" after a maintenance action.

## 7. Localization and UI Direction
*   **Language**: The application's user interface will be presented entirely in Hebrew.
*   **UI Direction**: All user interface elements will adhere to Right-to-Left (RTL) directionality, consistent with Hebrew language conventions.

## 8. Database Choice: SQL vs. NoSQL

The choice between SQL (relational) and NoSQL databases is critical, especially concerning schema evolution and migrations.

### A. NoSQL Database Considerations

*   **Benefits for Schema Flexibility**:
    *   **Dynamic Schemas**: NoSQL databases, particularly document-oriented ones, offer flexible schemas. This means you can add new fields to documents without requiring a full schema migration across the entire database, which can significantly reduce the overhead associated with "massing migrations" common in relational databases.
    *   **Agile Development**: Facilitates faster iteration and changes to data models as application requirements evolve.
*   **Trade-offs**:
    *   **Data Consistency**: Different NoSQL databases offer varying consistency models (e.g., eventual consistency), which might require careful consideration for data integrity, especially in financial or highly transactional contexts.
    *   **Querying Complexity**: While flexible, complex queries involving relationships between different data types (e.g., joining Users with Loans and Devices) can sometimes be more challenging or less performant than in a well-indexed relational database.
    *   **Data Modeling Paradigm**: Requires a different approach to data modeling, often favoring denormalization and embedding related data within documents.
    *   **Transaction Support**: ACID (Atomicity, Consistency, Isolation, Durability) transaction guarantees are typically stronger and more mature in relational databases.

### B. Recommendation

Given the application's entities (Users, Devices, Birthing Mothers, Loans, Maintenance, Activity Log) and the desire to avoid complex migrations, a **document-oriented NoSQL database** is a strong candidate.

*   **Suitable NoSQL Options**:
    *   **MongoDB**: A popular choice for its flexible document model and rich query language.
    *   **Google Cloud Firestore / AWS DynamoDB**: Managed NoSQL services that integrate well with serverless architectures (Lambda/Cloud Functions) and offer high scalability and availability.

These options allow for a more agile approach to data modeling, where entities can be stored as self-contained documents, and new attributes can be added without rigid schema alterations. Relationships between entities would typically be managed through embedded documents or references, depending on access patterns.

## 9. Deployment Strategy

This section outlines potential deployment strategies for the TENS Device Loan Management Application, considering both development and production environments.

### A. Local Development (Docker Compose)
For local development and testing, Docker Compose offers a consistent and isolated environment.

*   **Benefits**:
    *   **Consistency**: Ensures all developers work with the same environment, reducing "it works on my machine" issues.
    *   **Isolation**: Prevents conflicts with local system dependencies.
    *   **Ease of Setup**: A single command (`docker-compose up`) can bring up all necessary services (e.g., backend API, database).
    *   **Mimics Production**: Can closely resemble a containerized production environment, if applicable.
*   **Components**:
    *   **Backend Service**: A container running the application's backend API (e.g., Python with Flask/FastAPI, Node.js with Express).
    *   **Database**: A container running a relational database (e.g., PostgreSQL, MySQL) for data persistence.
    *   **(Optional) Frontend Service**: A container running the frontend application (e.g., React, Angular, Vue.js).
*   **Considerations**:
    *   Requires Docker Desktop or Docker Engine installed locally.
    *   Resource consumption can be higher than running services directly on the host.

### B. Production Deployment (Serverless - AWS Lambda / Google Cloud Functions)
For production environments, serverless functions like AWS Lambda or Google Cloud Functions offer scalability, cost-effectiveness, and reduced operational overhead.

*   **Benefits**:
    *   **Scalability**: Automatically scales to handle varying loads without manual intervention.
    *   **Cost-Effectiveness**: Pay-per-execution model, meaning you only pay when the function is actively running.
    *   **Reduced Operational Overhead**: No servers to provision, patch, or manage.
    *   **High Availability**: Built-in redundancy and fault tolerance.
*   **Considerations**:
    *   **Cold Starts**: Initial requests to an inactive function might experience a slight delay.
    *   **Execution Limits**: Functions have time and memory limits, which need to be considered for long-running or resource-intensive tasks.
    *   **State Management**: Serverless functions are stateless; persistent data needs to be stored in external services (e.g., databases, object storage).
    *   **Vendor Lock-in**: Reliance on a specific cloud provider's ecosystem.
*   **Components**:
    *   **API Gateway**: To expose the serverless functions as a RESTful API.
    *   **Serverless Functions (AWS Lambda / Google Cloud Functions)**: For handling backend logic (e.g., CRUD operations for entities, user authentication).
    *   **Database Service**: A managed database service (e.g., AWS RDS, Google Cloud SQL, DynamoDB, Firestore) for data persistence.
    *   **Frontend Hosting**: Static website hosting for the frontend application (e.g., AWS S3 + CloudFront, Google Cloud Storage + CDN).
*   **Technology Stack**:
    *   **Backend**: Node.js (e.g., Express.js, NestJS)
    
    
    ## 10. Local Development with Firebase Emulator Suite
    
    To facilitate local development and testing, especially when using Firebase services like Firestore or Cloud Functions, the Firebase Emulator Suite is an invaluable tool. It allows you to run local versions of Firebase services on your machine, providing an isolated and cost-free environment for development.
    
    ### A. What is the Firebase Emulator Suite?
    
    The Firebase Emulator Suite consists of standalone emulators for various Firebase products (e.g., Firestore, Realtime Database, Cloud Functions, Authentication, Hosting, Pub/Sub, Storage). It mimics the behavior of these services locally, enabling you to test your application without deploying to the cloud.
    
    ### B. Installation and Setup
    
    1.  **Install Node.js and npm**: Ensure you have Node.js (which includes npm) installed.
    2.  **Install Firebase CLI**:
        ```bash
        npm install -g firebase-tools
        ```
    3.  **Log in to Firebase**:
        ```bash
        firebase login
        ```
    4.  **Initialize Firebase Project (if not already done)**: Navigate to your project's root directory and run:
        ```bash
        firebase init
        ```
        During initialization:
        *   Select "Emulators" from the features.
        *   Choose the specific emulators you need (e.g., Firestore, Functions, Pub/Sub if using for background tasks, Authentication if using Firebase Auth).
        *   Firebase will create `firebase.json` (configuration) and `.firebaserc` (project aliases) files.
    
    ### C. Running the Emulators
    
    To start the selected emulators:
    ```bash
    firebase emulators:start
    ```
    This command will launch the emulators and provide a local UI (Emulator UI) accessible in your browser (usually at `http://localhost:4000`) where you can inspect your data, function logs, and authentication users.
    
    ### D. Integrating with Your Local Application
    
    #### 1. Backend (Node.js - Firebase Functions)
    
    If your backend logic is implemented as Firebase Cloud Functions, you will write your functions as usual. When running the emulators, your local environment will automatically use the local emulator versions of other Firebase services (like Firestore).
    
    **Example for connecting to Firestore emulator in Node.js function**:
    ```javascript
    // In your Firebase Function code (index.js or similar)
    if (process.env.FUNCTIONS_EMULATOR === 'true') {
      // Running in emulator
      process.env.FIRESTORE_EMULATOR_HOST = 'localhost:8080'; // Default Firestore emulator port
    }
    const admin = require('firebase-admin');
    admin.initializeApp();
    const db = admin.firestore();
    ```
    
    #### 2. Frontend (React)
    
    For your React frontend, you'll need to configure the Firebase SDK to connect to the emulators when running locally.
    
    **Example for connecting to Firestore emulator in React app**:
    ```javascript
    // In your Firebase initialization file (e.g., src/firebase.js)
    import firebase from 'firebase/app';
    import 'firebase/firestore';
    import 'firebase/auth'; // If using authentication
    
    const firebaseConfig = {
      // Your actual Firebase config (from Firebase console)
      apiKey: "...",
      authDomain: "...",
      projectId: "...",
      // etc.
    };
    
    // Initialize Firebase app
    const app = firebase.initializeApp(firebaseConfig);
    
    // Connect to emulators if running locally
    if (window.location.hostname === 'localhost') {
      app.firestore().useEmulator('localhost', 8080); // Default Firestore emulator port
      app.auth().useEmulator('http://localhost:9099'); // Default Auth emulator port
      // etc. for other services
    }
    
    export const db = app.firestore();
    export const auth = app.auth();
    // export other services
    ```
    
    ### E. Useful Emulator Commands
    
    *   **Start emulators**: `firebase emulators:start`
    *   **Run tests against emulators**: `firebase emulators:exec "your-test-command"` (e.g., `firebase emulators:exec "npm test"`)
    *   **Clear emulator data**: The Emulator UI provides an option to clear data for each service, or you can manually delete the `.firebase/emulators` directory.
    
    Using the Firebase Emulator Suite is key for efficient and isolated local development when building a Firebase-backed application.