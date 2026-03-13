# 🏠 StaySmart – Smart PG & Hostel Finder

## 📌 Project Overview
StaySmart is a full stack web application that helps students and working professionals find **verified PGs and hostels easily** based on their budget, location, and required amenities.

Many students moving to a new city struggle to find safe and affordable accommodation. Existing platforms often show **incomplete information, fake photos, or lack genuine reviews**.

StaySmart solves this problem by providing a **transparent, searchable, and student-friendly platform** where users can explore PGs, compare facilities, read reviews, and connect with property owners.

---

# 🎯 Problem Statement
Students relocating to cities for education or work face several challenges while finding accommodation:

- Lack of reliable PG/hostel information
- Fake or misleading property listings
- No easy way to compare facilities and prices
- Difficulty finding accommodation near colleges or workplaces
- Lack of trusted student reviews

StaySmart aims to solve this problem by building a **centralized platform for PG and hostel discovery**.

---

# 💡 Proposed Solution
StaySmart allows users to:

- 🔍 Search PGs and hostels based on **location and budget**
- 🏠 View **detailed property information**
- ⭐ Check **ratings and reviews**
- 🗺 View PGs on **maps based on proximity**
- 📊 Compare amenities like **WiFi, food, security, AC, parking**
- 🧑‍💼 Allow PG owners to **list and manage properties**

This platform creates a **transparent ecosystem connecting students and PG owners**.

---

# 🛠 Tech Stack

## Frontend
- ReactJS
- Tailwind CSS
- React Router

## Backend
- Node.js
- Express.js

## Database
- MongoDB

---

# 📋 Hackathon Requirements Implementation

## 1️⃣ Routing & Navigation
The application uses **React Router** to implement client-side routing.

Pages include:
- Home
- Login
- Signup
- Dashboard
- PG Listings
- Property Details
- Profile / Settings

---

## 2️⃣ React Hooks Usage

The project demonstrates the use of important React Hooks:

| Hook | Usage |
|-----|------|
| useState | Managing component state such as search filters and user inputs |
| useEffect | Fetching PG listings and API calls |
| useRef | Managing input focus and DOM interactions |
| useContext | Sharing global authentication and user data |

---

## 3️⃣ State Management
Global state management is implemented using **Context API**.

Used for:
- User authentication
- Theme preference
- Global application data

---

## 4️⃣ Authentication System

StaySmart includes a basic authentication system:

- User Signup
- User Login
- Password validation
- JWT-based authentication
- Protected routes for authenticated users

---

## 5️⃣ Theme Support

The application supports:

- 🌙 Dark Mode
- ☀️ Light Mode
- Theme toggle button

User preference can be persisted in **local storage**.

---

## 6️⃣ Search, Filtering & Sorting

Users can easily find PGs using:

- 🔍 Search by location
- 💰 Filter by budget
- 🏠 Filter by room type
- ⭐ Sort by rating
- 📍 Sort by distance

---

## 7️⃣ Debouncing

Debouncing is implemented for:

- Search bar input
- API requests triggered during typing

This improves **performance and reduces unnecessary API calls**.

---

## 8️⃣ Pagination

Pagination is implemented to efficiently display PG listings.

Implemented using:

- MongoDB `limit` and `skip`
- Frontend pagination UI

Example:
- 10 PG listings per page

---

## 9️⃣ CRUD Operations

The application supports complete database operations:

| Operation | Description |
|--------|-------------|
| Create | PG owners can add new property listings |
| Read | Users can browse available PGs |
| Update | Owners can edit property details |
| Delete | Owners can remove listings |

All operations interact with **Node.js + Express APIs and MongoDB**.

---

## 🔟 MongoDB Indexing

MongoDB indexing is implemented to improve query performance.

Examples:

- Index on **location**
- Index on **price**
- Index on **email for authentication**

This helps speed up **search and filtering queries**.

---

## 1️⃣1️⃣ MongoDB Aggregation

MongoDB aggregation pipelines are used for analytics features such as:

- Average PG rating
- Most popular PG locations
- Total number of PGs in a city
- Price distribution

Example use cases:

- Top-rated PGs
- PG availability statistics

---

## 1️⃣2️⃣ API Integration

REST APIs are built using **Node.js and Express**.

Features include:

- Property listing APIs
- User authentication APIs
- Review APIs
- Owner property management APIs

All APIs include:

- Proper error handling
- Status codes
- Loading states on frontend

---

## 1️⃣3️⃣ Form Handling & Validation

Forms implemented:

- Signup form
- Login form
- PG listing form
- Review form

Features include:

- Input validation
- Error messages
- Controlled components
- User feedback

---

## 1️⃣4️⃣ Responsive UI

The UI is fully responsive using **Tailwind CSS**.

Supported devices:

- Desktop
- Tablet
- Mobile

The design ensures **smooth and accessible user experience across devices**.

---

## 1️⃣5️⃣ Error Handling

Proper error handling is implemented across the application.

Examples:

- Backend API error responses
- Try–catch blocks in controllers
- Frontend error messages
- Loading and fallback states

---

# 🚀 Future Enhancements

Possible future improvements:

- 🗺 Google Maps integration
- 📸 Image verification for listings
- 🤖 AI-based PG recommendations
- 💬 Chat between tenants and owners
- 📅 Room booking system
- 🧾 Digital rental agreements

---

# 👨‍💻 Team / Author

Developed as part of the **Full Stack Hackathon Event**.

Project by:
**Sarthak Khalasi**

---

# ⭐ Conclusion

StaySmart aims to simplify the process of finding **safe, affordable, and verified PG/hostel accommodations** for students and professionals.

By combining **modern full stack technologies with smart search and filtering features**, the platform provides a reliable solution to a real-world problem faced by thousands of students every year.
