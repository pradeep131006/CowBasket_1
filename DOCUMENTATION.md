# Cow Basket Project Documentation

## 1. Index

| Section | Page Number |
|---------|-------------|
| 1. Index | 1 |
| 2. Introduction | 2 |
| 3. Project Purpose | 3 |
| 4. Brief Overview | 4 |
| 5. Hardware Requirements | 5 |
| 6. Software Requirements | 6 |
| 7. Technology Stack | 7 |
| 8. Visual Diagrams (DFD, Control Flow) | 8-12 |
| 9. Project Installation Guide | 13-14 |
| 10. Folder Structure Analysis | 15-16 |
| 11. Frontend Architecture | 17-19 |
| 12. Backend Architecture (Django) | 20-22 |
| 13. Database Schema | 23-24 |
| 14. UI Screenshots & Descriptions | 25-35 |
| 15. Code Screenshots & Descriptions | 36-48 |
| 16. Conclusion | 49 |
| 17. Future Scope | 50 |

---

## 9. Project Installation Guide

To set up the **Cow Basket** project locally, follow these steps:

### 9.1 Frontend Setup (React)
1.  Navigate to the frontend directory: `cd CowBasket_1`
2.  Install dependencies: `npm install`
3.  Start the development server: `npm run dev`
4.  Open `http://localhost:5173` in your browser.

### 9.2 Backend Setup (Django)
1.  Navigate to the backend directory: `cd "Cowbasket Bacckend/core"`
2.  Create a virtual environment: `python -m venv venv`
3.  Activate the virtual environment:
    - Windows: `venv\Scripts\activate`
    - Unix/macOS: `source venv/bin/activate`
4.  Install requirements: `pip install django djangorestframework django-cors-headers`
5.  Run migrations: `python manage.py migrate`
6.  Start the server: `python manage.py runserver`

---

## 10. Folder Structure Analysis

### 10.1 Frontend (`CowBasket_1`)
- **`public/`**: Static assets like icons and robots.txt.
- **`src/`**: Core source code.
    - **`assets/`**: Images, fonts, and styles.
    - **`components/`**: Reusable UI parts (Navbar, Footer, etc.).
    - **`pages/`**: Main page components (Index, Donation, Products).
    - **`lib/`**: Utility functions and configurations.
- **`package.json`**: Dependency management and scripts.

### 10.2 Backend (`Cowbasket Bacckend`)
- **`core/`**: Main project configuration.
- **`accounts/`**: User-related logic and authentication.
- **`donations/`**: Donation processing and tracking.
- **`ngos/`**: NGO profile management.
- **`db.sqlite3`**: Local database file.

---

## 2. Introduction

**Cow Basket** is a dedicated platform designed to bridge the gap between compassionate donors and Gausalas (cow shelters). In many parts of India, cow protection and care are deeply rooted in cultural and spiritual values. However, many shelters struggle with resources, funding, and visibility. **Cow Basket** provides a centralized digital solution where individuals can contribute to the welfare of cows through donations, adoptions, and specialized seva (service) programs.

The project leverages modern web technologies to create a seamless experience for users who wish to support this cause, ensuring transparency and ease of access to various charitable activities.

---

## 3. Project Purpose

The primary purpose of the **Cow Basket** project is to:
1.  **Facilitate Cow Welfare**: Provide a robust platform for raising funds for cow fodder, medical care, and shelter maintenance.
2.  **Enable Digital Adoption**: Allow users to "adopt" a cow virtually, supporting its life-long care while receiving regular updates.
3.  **Promote Transparency**: Use a digital ledger and reporting system to show donors exactly how their contributions are being utilized.
4.  **Connect NGOs and Donors**: Act as a marketplace/aggregator for verified NGOs and Gaushalas to reach a wider audience.
5.  **Encourage Volunteerism**: Provide information and registration for individuals who want to dedicate their time to cow service.

---

## 4. Brief Overview

**Cow Basket** consists of a high-performance frontend built with **React** and a scalable backend powered by **Django**. 

- **Frontend**: Offers a responsive, intuitive UI where users can browse through different "Seva" types (Feeding, Medical, Adoption, etc.), view cow profiles, and make secure donations. It uses **Tailwind CSS** for styling and **Shadcn UI** for high-quality components.
- **Backend**: Handles user authentication, donation tracking, NGO management, and data persistence using a **Django REST Framework** API.
- **Integrations**: Features integration with payment gateways (simulated or real) and potentially Supabase for some real-time features or initial setup.

The workflow involves users selecting a specific cause, entering their details, and completing a donation, which is then recorded and processed by the backend.

---

## 5. Hardware Requirements

### Minimum Requirements
- **Processor**: Intel Core i3 (7th Gen) or equivalent.
- **RAM**: 8 GB.
- **Storage**: 20 GB of available space.
- **Internet**: 1 Mbps connection for basic usage.

### Recommended Requirements
- **Processor**: Intel Core i5 (10th Gen) or higher.
- **RAM**: 16 GB.
- **Storage**: 50 GB SSD.
- **Internet**: 10 Mbps+ for smooth development and media loading.

---

## 6. Software Requirements

### Development Environment
- **Operating System**: Windows 10/11, macOS, or Linux (Ubuntu recommended).
- **Node.js**: v18.0.0 or higher.
- **Python**: v3.10.0 or higher.
- **Package Managers**: npm, yarn, or bun.
- **Code Editor**: VS Code (Recommended) with ESLint and Prettier.

### Production/Deployment
- **Web Server**: Nginx or Apache.
- **Application Server**: Gunicorn (for Django), Vite (for Frontend).
- **Database**: SQLite3 (Development), PostgreSQL (Production).
- **Version Control**: Git & GitHub.

---

## 7. Technology Stack

### Frontend
- **Framework**: React.js (Vite)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **UI Components**: Shadcn UI, Radix UI
- **State Management**: React Query (TanStack Query)
- **Icons**: Lucide React

### Backend
- **Framework**: Django
- **API**: Django REST Framework (DRF)
- **Authentication**: Django Contrib Auth, JWT (optional)
- **Database**: SQLite3 (as seen in `db.sqlite3`)
- **CORS**: django-cors-headers

---

## 8. Visual Diagrams

### Data Flow Diagram (DFD - Level 1)

```mermaid
graph TD
    User((User)) -->|Selects Seva| Frontend[React Frontend]
    User -->|Enters Donation Details| Frontend
    Frontend -->|POST /api/donations/| Backend[Django Backend]
    Backend -->|Validate & Save| DB[(Database)]
    Backend -->|Success Response| Frontend
    Frontend -->|Display Receipt| User
    Admin((Admin)) -->|Manage NGOs/Cows| Backend
    Backend -->|Update Records| DB
```

### Control Flow Diagram

```mermaid
flowchart TD
    Start([Start App]) --> Home[Home Page]
    Home --> Nav{User Choice}
    Nav -->|Browse| Products[Products/Cows Page]
    Nav -->|Donate| DonationForm[Donation Page]
    Nav -->|About| About[About Section]
    
    DonationForm --> Validate{Form Valid?}
    Validate -->|No| ShowError[Display Errors]
    ShowError --> DonationForm
    Validate -->|Yes| APIRequest[Call Django API]
    
    APIRequest --> AuthCheck{Auth Required?}
    AuthCheck -->|Yes| Login[Login/Register]
    AuthCheck -->|No| Process[Process Donation]
    
    Process --> SaveDB[Save to SQLite]
    SaveDB --> Success[Success UI]
    Success --> End([End])
```

---

## 9. Frontend Architecture

The frontend is built as a single-page application (SPA) using **React 18** and **Vite**. The architecture follows a component-based design pattern, ensuring reusability and maintainability.

### Key Components:
- **Navbar**: Responsive navigation with links to Home, Products, and Donation.
- **HeroSection**: Visual entry point with a call to action.
- **SevaCards**: Individual cards representing different types of service (Medical, Feeding, Adoption).
- **ProductGrid**: Displays Panchgavya products like Ghee, Dhoop, and Manure.

### State Management:
- **React Hooks**: Used for local UI state (`useState`, `useEffect`).
- **React Query**: Used for fetching and caching data from the Django API.

---

## 10. Backend Architecture (Django)

The backend is a robust RESTful API built with **Django 6.0** and **Django REST Framework**.

### Modular Structure:
- **Accounts**: Manages user registration, login, and profile management.
- **Donations**: Handles the core logic of recording and processing contributions.
- **NGOs**: Manages information about different Gaushalas and organizations.

### API Endpoints:
- `GET /api/donations/`: List all donations.
- `POST /api/donations/`: Create a new donation record.
- `GET /api/ngos/`: List all verified NGOs.

---

## 11. Database Schema

The system uses a relational database (SQLite for development) with the following key models:

### Donation Model:
| Field | Type | Description |
|-------|------|-------------|
| id | Integer (PK) | Unique identifier |
| user | ForeignKey | Reference to the User who donated |
| ngo | ForeignKey | Reference to the NGO receiving the fund |
| amount | Decimal | The donation amount in INR |
| timestamp | DateTime | When the donation was made |

---

## 12. UI Screenshots & Descriptions

### 12.1 Home Page
The Home Page features a large hero section with high-quality imagery of cows and peaceful Gaushala environments. It introduces the mission of "Cow Basket" and provides quick links to "Donate" and "Adopt".

**Description:**
- **Navigation Bar**: Sticky header with logo and menu.
- **Impact Stats**: Real-time counter of cows protected and donors joined.
- **Testimonials**: Stories from regular donors and volunteers.

### 12.2 Donation Page
The Donation Page is designed to be user-friendly, allowing users to select a "Seva" type and an amount with just a few clicks.

**Description:**
- **Seva Selection**: Sidebar with icons for Medical, Feeding, and Adoption.
- **Amount Presets**: Quick-select buttons for standard donation amounts (₹3,000, ₹6,000, etc.).
- **Custom Amount**: Input field for specific donation values.
- **Personal Info**: Form for name, email, and PAN card details for tax exemptions.

### 12.3 Products Page
This section showcases the "Panchgavya" products produced by the Gaushalas. Purchasing these products provides a sustainable income stream for cow care.

**Description:**
- **Product Cards**: High-quality images with price tags and "Buy Now" buttons.
- **Categories**: Filterable list for Dairy, Havan Essentials, and Garden supplies.

---

## 13. Code Snippets & Descriptions

### 13.1 Frontend: Donation Logic (`Donation.tsx`)
This snippet shows how the donation state is managed and how the handleDonate function triggers a payment simulation.

```typescript
const handleDonate = () => {
  // Implement payment logic here
  console.log("Donating:", {
    seva: selectedSeva.title,
    frequency,
    amount,
    ...formData
  });
  alert(`Thank you for your donation of ₹${amount}!`);
};
```

### 13.2 Backend: Donation Model (`models.py`)
The Django model ensures data integrity by linking donations to both users and NGOs.

```python
class Donation(models.Model):
    user = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
    ngo = models.ForeignKey(NGO, on_delete=models.CASCADE)
    amount = models.DecimalField(max_digits=10, decimal_places=2)
```

---

## 14. Conclusion

The **Cow Basket** project successfully demonstrates how technology can be used to promote animal welfare and spiritual service. By providing a centralized, transparent platform, it encourages more people to participate in the care of cows, ensuring that Gaushalas have the resources they need to thrive.

---

## 15. Future Scope

1.  **Mobile Application**: Developing native Android and iOS apps for easier access.
2.  **Blockchain Integration**: For immutable records of every donation.
3.  **Live Streaming**: Providing donors with 24/7 live feeds from the Gaushalas where their adopted cows reside.
4.  **E-commerce Expansion**: A full-fledged store for organic and Vedic products.
