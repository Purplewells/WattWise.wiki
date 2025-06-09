## 🧑‍🏫 Project Setup & Basic Architecture
* Initialise a new React application with TypeScript and Bootstrap styling.  
* Set up Prisma ORM with a MySQL connection to the 'meter' database.  
* Create a folder structure separating components, pages, services, and types.  
* Add routing with React Router v6 and configure basic role-based route guards (Admin, Engineer, Customer).  
* Include a global context or hook for user authentication and role management.

## 🧑‍🤝‍🧑Authentication & User Management
* Implement a login and registration system with form validation using React Hook Form.  
* Use JWT tokens for authentication and store them securely in localStorage or HttpOnly cookies.  
* Create user roles: Admin, Engineer, Customer, and enforce role-based UI rendering and route protection.  
* Build the User entity in Prisma with the following properties: id, name, email, passwordHash, role, createdDate, and modifiedDate.  
* Create backend APIs for user CRUD operations, including role assignments, accessible only to Admin.

## 🐁 Service Providers
* Design the ServiceProvider entity and CRUD API to manage electric service providers.  
* Create the Meter entity linked to a ServiceProvider, with attributes like serialNumber, location, subscriptionStartDate, subscriptionEndDate, batteryStatus, signalStrength, createdDate, modifiedDate.  
* Build UI pages for Admin to manage ServiceProviders and Meters, including assigning meters to ServiceProviders.  
* Allow the admin to assign meters to customers, and display the assigned meters for each customer on their dashboard.

## 🫎 Dashboard & Usage Display
Create a Dashboard page that summarises key information depending on the role:  
- Admin sees system-wide stats, total meters, users, and alerts.  
- The engineer sees assigned meters and pending maintenance tasks.  
- Customer sees their meter usage and credit balance.  
Use charts (e.g., Recharts or Chart.js) to display electricity consumption trends over time.  
Fetch usage data via API and update in real-time or on page refresh.


## 👌Alerts & Notifications
* Could you implement an alert system that tracks meter issues such as low credit, low battery, or signal loss?  
* Create APIs to fetch, create, update, and delete alerts.  
* Display alerts on a dedicated page and a notification badge on the navigation bar.  
* Allow users to set alert preferences (email, SMS, or in-app).  
* Admins can configure global alert thresholds via a settings page.

## 🤞Credit Top-Up System
* Build a Top-Up feature where Customers can add credit to their meter accounts.  
* Could you create a secure payment simulation or integration for processing top-ups?  
* Store top-up transactions with details like amount, date, and processedBy (user/admin).  
* Admins can perform manual top-ups for customers through an admin panel.  
* Show credit balance and transaction history on the Customer’s profile page.

## 🙌 Meter maintenance & Firmware
* Develop maintenance logs where Engineers can record meter inspections and fixes.  
* Create APIs and UI to manage firmware versions and updates for meters.  
* Include connectivity status monitoring for meters and allow Engineers to see offline or malfunctioning meters.  
* Display historical maintenance data per meter accessible to engineers and admins.

## 🦒 Role-Based Navigation & UI 
* Create a dynamic sidebar and navbar that show different menu items depending on the logged-in user's role.  
* Implement a profile avatar dropdown with links to Profile, Settings, and Logout.  
* Please use responsive design using Bootstrap components for desktop and mobile usability.


 
