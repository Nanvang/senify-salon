DAY 8 ASSIGNMENT

CHOOSING YOUR TECH STACK

Project Name: Senify Salon — Website, Booking and Management System

Project Type: Salon Website and Appointment Management System

Development Stage: Planning, UI Design and Interactive Prototyping



PART 1: CORE SYSTEM MODULES AND USERS

1.1 PROJECT OVERVIEW

Senify Salon is a beauty salon project designed to help customers explore beauty services, view hairstyles, request appointments and communicate with salon staff.

The system will also help salon management organize appointments, manage stylists, maintain customer records and reduce booking conflicts.

The project will consist of a customer-facing website and an administrative dashboard.

1.2 CORE SYSTEM MODULES

1. Homepage

Introduces Senify Salon, displays important information and provides navigation to other sections.

2. Services

Displays available beauty services, descriptions and pricing information where applicable.

3. Gallery

Shows hairstyles, beauty treatments and previous salon work.

4. Online Booking

Allows customers to select a service, preferred stylist, appointment date and time.

5. WhatsApp Booking

Allows customers to contact the salon through WhatsApp to request appointments.

6. Booking Management

Allows salon staff to review, confirm, decline and reschedule appointments.

7. Admin Dashboard

Provides an overview of appointments, pending requests, confirmed bookings, cancellations and recent booking activities.

8. Stylist Management

Allows authorized staff to manage stylist information, working schedules and availability.

9. Customer Management

Stores customer information and appointment history.

10. Contact

Provides contact information and communication options for customers.

1.3 SYSTEM USERS AND ROLES

Customers

Customers can view services, explore the gallery, request appointments and receive booking status updates.

Customers cannot access administrative records or approve appointments.

Salon Staff

Staff can view relevant bookings, check appointment availability, manage assigned schedules and update appointment statuses according to their permissions.

Salon Administrator

The administrator can manage appointments, services, stylists, customer records and other salon operations.

The administrator has broader access than regular salon staff.

1.4 BOOKING PROCESS

The proposed booking process will work as follows:

1. A customer visits the Senify Salon website.
2. The customer selects a beauty service.
3. The customer chooses a preferred date and time.
4. The system checks appointment availability.
5. The customer submits a booking request.
6. The booking status becomes Pending Staff Confirmation.
7. Salon staff review the request.
8. Staff confirm, decline or reschedule the appointment.
9. The customer receives an updated booking status through the planned communication process.

Appointments received through WhatsApp will also be entered into the same system by staff to help prevent scheduling conflicts.



PART 2: SYSTEM STRUCTURE

2.1 SELECTED ARCHITECTURE

I selected a combined application structure, also known as monolithic architecture.

This means the customer website, backend functions and administrative dashboard will be maintained within one application project.

The application will connect to a relational database and a separate file storage service.

2.2 PROPOSED SYSTEM STRUCTURE

Frontend

The frontend will provide the customer website and administrative interface.

It will allow users to interact with the system through pages, buttons, forms and navigation menus.

Backend

The backend will process booking requests, check appointment availability, manage customer records and enforce staff permissions.

Database

The database will store structured information such as customer details, services, staff records, appointments and booking statuses.

File Storage

A separate storage service will hold salon photographs and gallery images.

2.3 WHY I CHOSE A COMBINED STRUCTURE

I selected this approach for the following reasons:

1. Senify Salon is starting as a relatively small business application.
2. A single application project is easier for me to understand and maintain as a beginner.
3. The frontend and backend can be developed together.
4. It reduces the need to manage separate frontend and backend deployments.
5. The application can be expanded as the business grows.

I considered using separate frontend and backend applications, but the additional deployment and maintenance requirements are unnecessary at this stage.

If the application becomes more complex or experiences significantly higher traffic, the structure can be reviewed.

2.4 DATABASE DESIGN

The proposed database will contain the following tables:

Customers

Stores customer names, phone numbers and other necessary contact information.

Services

Stores service names, descriptions, prices and estimated durations.

Staff

Stores stylist information and availability schedules.

Bookings

Stores appointment dates, times, services, assigned stylists, customers and booking statuses.

Admin Users

Stores administrative accounts and access roles.

The relationships between these tables will help identify which customer requested an appointment, which service was selected and which stylist is assigned.



PART 3: TECHNOLOGY SELECTION AND REASONS

3.1 PROPOSED TECHNOLOGY STACK

Frontend: HTML, CSS and JavaScript

Backend: Node.js and Express.js

Database: PostgreSQL

Image Storage: Supabase Storage

Hosting: Render

Version Control: Git and GitHub

UI Design: Google Stitch

Interactive Prototype: Figma Make

3.2 FRONTEND — HTML, CSS AND JAVASCRIPT

I selected HTML, CSS and JavaScript because I have already started developing the Senify Salon website using these technologies.

HTML will provide the structure of the website.

CSS will control the appearance, including colours, fonts, spacing and responsive layouts.

JavaScript will manage interactive functions such as navigation, form validation and booking requests.

I considered React and Next.js, but I decided to continue with plain JavaScript for the initial version.

This will allow me to strengthen my understanding of web development before introducing additional frameworks.

3.3 BACKEND — NODE.JS AND EXPRESS.JS

I selected Node.js and Express.js to manage server-side operations.

The backend will be responsible for:

1. Receiving booking requests.
2. Checking appointment availability.
3. Managing appointment statuses.
4. Processing customer and staff information.
5. Enforcing administrative access permissions.
6. Connecting the application to the database.

I selected Node.js because it allows me to use JavaScript for both frontend and backend development.

Express.js provides a straightforward way to create server routes and manage requests.

3.4 DATABASE — POSTGRESQL

I selected PostgreSQL because Senify Salon will manage structured information that is connected through relationships.

For example, an appointment is connected to a customer, a service and a stylist.

PostgreSQL supports relational tables, constraints and transactions that can help maintain accurate appointment records.

I also considered MySQL and MongoDB.

MySQL is another suitable relational database, but I selected PostgreSQL for this project.

MongoDB supports flexible document storage, but a relational database better matches the booking relationships required by Senify Salon.

3.5 FILE STORAGE — SUPABASE STORAGE

I selected Supabase Storage to manage salon photographs and gallery images.

The database will store image references, while the storage service will hold the actual files.

This separates structured business information from media files.

3.6 HOSTING — RENDER

I selected Render as the proposed hosting platform because it supports Node.js applications.

My existing static website can run on GitHub Pages, but GitHub Pages cannot execute the planned Node.js backend.

Render is therefore a suitable candidate for deploying the combined application.

Before deployment, I will review hosting costs, service limits and database connection requirements.

3.7 VERSION CONTROL — GIT AND GITHUB

Git will help me track changes made during development.

GitHub will store the project source code, maintain development history and make assignment submission easier.



PART 4: DESIGN DIRECTION AND REFERENCES

4.1 SELECTED DESIGN STYLE

The Senify Salon website will use a clean, professional beauty salon design.

The selected brand colours are:

1. Chocolate brown
2. Cream
3. Gold
4. White

The design should communicate beauty, comfort, confidence and professionalism.

The website will use readable typography, quality salon photography, clear navigation and simple booking forms.

4.2 DESIGN REFERENCES

I selected three design references.

Reference 1 — Administrative Dashboard

I studied a clinic management dashboard to understand how administrative information can be organized.

This reference helped me plan the dashboard overview, appointment statistics, customer records and booking management sections.

Reference 2 — Mobile Salon Booking Application

I studied a mobile salon booking interface to understand service selection, appointment forms and customer navigation.

This reference helped me plan a booking experience that is easy to use on a mobile phone.

Reference 3 — Professional Salon Website

I studied a professional salon website to understand homepage layout, service presentation, salon photography, typography and navigation.

I adapted these references to suit the Senify Salon brand rather than copying them directly.

4.3 GOOGLE STITCH DESIGNS

Using Google Stitch, I created four desktop screens:

1. Homepage
2. Booking Form
3. Booking Request Received
4. Admin Dashboard

I also created three mobile customer screens:

1. Mobile Homepage
2. Mobile Booking Form
3. Pending Booking Confirmation

These designs helped me understand how the proposed system should appear on desktop and mobile devices.

4.4 FIGMA MAKE PROTOTYPE

After completing the interface designs, I transferred my design work into Figma and used Figma Make to create an interactive prototype.

The prototype includes customer-facing pages, booking navigation, staff login and administrative screens.

The administrative interface includes:

1. Dashboard Overview
2. Booking Management
3. Appointment Status Filters
4. Stylist Management
5. Customer Management
6. WhatsApp Booking Management

4.5 PROTOTYPE TESTING

I tested the customer booking navigation and confirmed that the booking form opens.

I also accessed the administrative dashboard and tested booking status changes.

During testing, I manually confirmed a pending appointment and cancelled another appointment.

These actions demonstrated how staff could manage booking statuses through the administrative interface.

The dashboard also displays appointment statistics, customer details, services, booking sources and appointment schedules.

However, the prototype currently uses sample information.

Real database storage, secure authentication, booking notifications and production deployment have not yet been implemented.

4.6 DESIGN DECISION

I selected Google Stitch because it helped me create interface designs quickly.

I selected Figma Make because it allowed me to demonstrate how customers and staff would interact with the proposed system before development.

These tools helped me identify the pages, navigation and functions required for the actual application.



PART 5: FINAL CONCLUSION

The Senify Salon project is intended to make salon appointments easier for customers and more organized for salon staff.

After reviewing the project requirements, I decided to build a combined application using HTML, CSS and JavaScript for the frontend, Node.js and Express.js for the backend, and PostgreSQL for structured data storage.

Supabase Storage will manage gallery images, while Render is the proposed hosting platform.

I selected these technologies because they suit the project's current size, support the planned booking features and allow me to build on the JavaScript knowledge I am developing.

For the design, I studied three references and created desktop and mobile screens in Google Stitch.

I then used Figma Make to create an interactive prototype covering the customer booking process and administrative dashboard.

One important decision was to require staff confirmation before an appointment becomes confirmed.

This will help the salon manage availability and reduce booking conflicts when the full system is developed.

The project is currently at the planning, design and prototype stage.

The next development phase will focus on building the backend, connecting PostgreSQL, implementing secure staff authentication and storing real booking records.

My final decision is to begin with a manageable application structure, complete the essential booking features and expand the system based on the salon's actual needs.

---

PROJECT LINKS

GitHub Repository:

https://github.com/Nanvang/senify-salon

Existing Website:

https://nanvang.github.io/senify-salon/

Figma Prototype:https://www.figma.com/proto/sr13uOk1wxwHLkuTt3xNZD/Untitled?node-id=1-3&t=wM5yrsIjAwYidDFh-1&scaling=contain&content-scaling=responsive&page-id=0%3A1&starting-point-node-id=1%3A3


Google Stitch Designs:https://stitch.google.com/projects/17016202056470429359
