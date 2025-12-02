<div align="center">

<table>
<tr>
<td width="150" align="center">
  <img src="Logo.png" alt="DriveU Logo" width="120" height="120" style="border-radius: 50%; background: white; padding: 10px;">
</td>
<td width="600" align="left" valign="middle">
  <h1 style="margin: 0; font-size: 2.5em; color: #1E3A8A;">🚗 DriveU</h1>
  <p style="margin: 5px 0 0 0; font-size: 1.1em; color: #6B7280;">Effortless Reliable Personal Mobility Access</p>
</td>
</tr>
</table>

<br>

<div>
  <img src="https://img.shields.io/badge/License-Proprietary-blue" alt="License">
  <img src="https://img.shields.io/badge/Status-Active-brightgreen" alt="Status">
  <img src="https://img.shields.io/badge/Version-1.0.0-orange" alt="Version">
  <img src="https://img.shields.io/badge/Platform-Web-blue" alt="Platform">
  <img src="https://img.shields.io/badge/Framework-React--FastAPI-blueviolet" alt="Framework">
  <img src="https://img.shields.io/badge/Database-MongoDB-green" alt="Database">
</div>

<br>

<p style="font-size: 1.2em; color: #2C2C2C;">
  <strong>Revolutionizing Personal Mobility Through Intelligent Driver Matching</strong> 🚀
</p>

<hr>

<div>
  <a href="#-overview">📖 Documentation</a> •
  <a href="#-key-features">✨ Features</a> •
  <a href="#-system-architecture">🏗️ Architecture</a> •
  <a href="#-technology-stack">🛠️ Tech Stack</a> •
  <a href="#-workflows">🔄 Workflows</a> •
  <a href="#-installation--setup">🚀 Getting Started</a>
</div>

</div>

---

## 🎯 Overview

**DriveU** is a comprehensive, production-ready platform that connects car owners with RTO-verified professional drivers for on-demand driving services. Think of it as **"Uber for hiring drivers to drive YOUR car"** rather than booking a cab.

### Core Value Proposition

- 🚗 **Your car, our verified drivers** - Use your own vehicle with professional drivers
- ⏰ **Flexible hourly plans** - Book for 2, 4, 6, 8, 12, or 24 hours
- 📍 **Real-time tracking** - GPS-based location services and navigation
- 🔒 **RTO-verified drivers** - Safety and trust through verification
- 💰 **Transparent pricing** - Clear hourly rates with no hidden fees
- 📱 **Easy booking** - Simple, intuitive booking process with OTP verification

---

## ✨ Key Features

### For Car Owners

- ✅ **User Registration & Authentication**
  - Email/password registration
  - Google OAuth sign-in
  - Remember me (30-day persistent login)
  - Profile management with car details

- ✅ **Smart Location Search**
  - Unlimited location search using OpenStreetMap Nominatim API
  - Real-time autocomplete suggestions
  - "Choose on Map" interactive selection
  - Distance and ETA calculations

- ✅ **Driver Discovery & Booking**
  - View nearby drivers within 5km radius
  - Interactive map with driver locations
  - Driver profiles with ratings, experience, and skills
  - Hourly plan selection (2h to 24h)
  - Booking confirmation with OTP

- ✅ **Trip Management**
  - Active trip tracking
  - OTP display and sharing
  - Booking history
  - Trip status updates

### For Drivers

- ✅ **Driver Registration**
  - License verification
  - Experience and skills profiling
  - Availability status management

- ✅ **Booking Management**
  - Receive nearby booking requests (< 5km)
  - Accept or deny requests
  - OTP verification at pickup
  - Trip completion tracking

- ✅ **Earnings & Analytics**
  - Daily, weekly, monthly earnings tracking
  - Trip history
  - Performance metrics
  - Rating and review system

### Platform Features

- ✅ **Real-time Location Services**
  - GPS tracking
  - Interactive maps with Leaflet
  - Route navigation
  - Distance calculations

- ✅ **Security & Verification**
  - JWT-based authentication
  - OTP generation and verification (10-minute expiry)
  - Password hashing (bcrypt)
  - Protected API routes

- ✅ **Modern UI/UX**
  - Fully responsive design (mobile, tablet, desktop)
  - Smooth animations and transitions
  - Intuitive navigation
  - Professional color scheme

---

## 🔄 Workflows

### Booking Flow (Car Owner)

```mermaid
sequenceDiagram
    participant Owner
    participant Frontend
    participant Backend
    participant Database
    participant Driver

    Owner->>Frontend: Search Destination
    Frontend->>Backend: Location Search API
    Backend->>Backend: Geocode Location
    Backend-->>Frontend: Location Results
    
    Owner->>Frontend: Select Hourly Plan
    Frontend->>Frontend: Calculate Fare
    
    Owner->>Frontend: View Available Drivers
    Frontend->>Backend: Get Nearby Drivers API
    Backend->>Database: Query Drivers (< 5km)
    Database-->>Backend: Driver List
    Backend-->>Frontend: Available Drivers
    
    Owner->>Frontend: Select Driver & Confirm
    Frontend->>Backend: Create Booking API
    Backend->>Backend: Generate OTP
    Backend->>Database: Save Booking
    Database-->>Backend: Booking Created
    Backend-->>Frontend: Booking Confirmation + OTP
    
    Frontend->>Driver: Notification (Real-time)
    Driver->>Backend: Accept Booking
    Backend->>Database: Update Booking Status
    Backend-->>Frontend: Booking Accepted
    
    Driver->>Backend: Verify OTP at Pickup
    Backend->>Backend: Validate OTP
    Backend->>Database: Update Trip Status
    Backend-->>Driver: Trip Started
    
    Driver->>Backend: Complete Trip
    Backend->>Database: Finalize Booking
    Backend-->>Owner: Trip Completed
    Backend-->>Driver: Earnings Updated
```

### Driver Matching & Request Flow

```mermaid
flowchart TD
    A[Owner Creates Booking] --> B[Backend Calculates Location]
    B --> C[Find Drivers Within 5km Radius]
    C --> D{Drivers Available?}
    
    D -->|Yes| E[Filter by Availability Status]
    D -->|No| F[Return No Drivers Message]
    
    E --> G[Sort by Distance & Rating]
    G --> H[Display Drivers on Map]
    
    H --> I[Owner Selects Driver]
    I --> J[Generate OTP]
    J --> K[Create Booking Record]
    K --> L[Send Notification to Driver]
    
    L --> M{Driver Accepts?}
    M -->|Yes| N[Update Booking Status]
    M -->|No| O[Notify Owner - Find Alternative]
    
    N --> P[Driver Navigates to Pickup]
    P --> Q[Driver Enters OTP]
    Q --> R{OTP Valid?}
    
    R -->|Yes| S[Start Trip]
    R -->|No| T[Show Error - Retry]
    
    S --> U[Driver Completes Trip]
    U --> V[Update Earnings]
    V --> W[Update Ratings]
    W --> X[End Flow]
    
    O --> C
    T --> Q
```

### Authentication Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant Database
    participant Google

    alt Email/Password Registration
        User->>Frontend: Enter Registration Details
        Frontend->>Backend: POST /auth/register
        Backend->>Backend: Hash Password (bcrypt)
        Backend->>Database: Save User
        Database-->>Backend: User Created
        Backend-->>Frontend: Success Response
    else Google OAuth (Owners Only)
        User->>Frontend: Click Google Sign In
        Frontend->>Google: OAuth Request
        Google-->>Frontend: Authorization Code
        Frontend->>Backend: POST /auth/google
        Backend->>Google: Verify Token
        Google-->>Backend: User Info
        Backend->>Database: Create/Update User
        Database-->>Backend: User Data
    end
    
    Backend->>Backend: Generate JWT Token
    Backend-->>Frontend: JWT Token + User Data
    
    Frontend->>Frontend: Store Token (sessionStorage/localStorage)
    Frontend->>Frontend: Redirect to Dashboard
```

### OTP Verification Flow

```mermaid
stateDiagram-v2
    [*] --> BookingCreated: Owner Creates Booking
    BookingCreated --> OTPGenerated: System Generates 4-Digit OTP
    OTPGenerated --> OTPDisplayed: Show OTP to Owner
    OTPDisplayed --> OTPShared: Owner Shares OTP with Driver
    
    OTPDisplayed --> OTPExpired: 10 Minutes Pass
    OTPExpired --> [*]: OTP Invalid
    
    OTPShared --> DriverAtPickup: Driver Arrives at Location
    DriverAtPickup --> OTPEntered: Driver Enters OTP
    OTPEntered --> OTPValidated: Backend Validates OTP
    
    OTPValidated --> OTPValid: OTP Matches & Not Expired
    OTPValidated --> OTPInvalid: OTP Mismatch or Expired
    
    OTPValid --> TripStarted: Update Booking Status
    TripStarted --> TripInProgress: Driver Navigates
    TripInProgress --> TripCompleted: Driver Completes Trip
    TripCompleted --> [*]
    
    OTPInvalid --> OTPEntered: Retry Entry
```

### System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        A[React Frontend<br/>Port 3000]
        A1[Landing Page]
        A2[Login/Signup]
        A3[Owner Dashboard]
        A4[Driver Dashboard]
        A --> A1
        A --> A2
        A --> A3
        A --> A4
    end
    
    subgraph "API Layer"
        B[FastAPI Backend<br/>Port 8000]
        B1[Auth Routes]
        B2[Booking Routes]
        B3[User Routes]
        B4[Location Routes]
        B --> B1
        B --> B2
        B --> B3
        B --> B4
    end
    
    subgraph "Business Logic"
        C1[Authentication Service]
        C2[Booking Service]
        C3[Location Service]
        C4[OTP Service]
        B1 --> C1
        B2 --> C2
        B3 --> C1
        B4 --> C3
        B2 --> C4
    end
    
    subgraph "Data Layer"
        D[(MongoDB<br/>Database)]
        D1[Users Collection]
        D2[Bookings Collection]
        D3[Locations Collection]
        D --> D1
        D --> D2
        D --> D3
    end
    
    subgraph "External Services"
        E1[OpenStreetMap<br/>Nominatim API]
        E2[Google OAuth]
        E3[Leaflet Maps]
        C3 --> E1
        C1 --> E2
        A --> E3
    end
    
    A <-->|HTTP/REST| B
    C1 --> D1
    C2 --> D2
    C3 --> D3
    C4 --> D2
```

---

## 🛠️ Technology Stack

### Frontend

| Technology | Version | Purpose |
|------------|---------|---------|
| **React** | 18.2.0 | UI library |
| **React Router DOM** | 6.20.0 | Client-side routing |
| **React Leaflet** | 4.2.1 | Interactive maps |
| **Leaflet** | 1.9.4 | Map rendering |
| **Lucide React** | 0.294.0 | Icon library |
| **CSS3** | - | Styling (no frameworks) |

### Backend

| Technology | Version | Purpose |
|------------|---------|---------|
| **Python** | 3.10+ | Programming language |
| **FastAPI** | 0.104.1 | Web framework |
| **Uvicorn** | 0.24.0 | ASGI server |
| **Pydantic** | 2.5.0 | Data validation |
| **MongoDB** | 6.0+ | Database |
| **Beanie** | 1.23.6 | MongoDB ODM |
| **Motor** | 3.3.2 | Async MongoDB driver |
| **JWT** | 3.3.0 | Authentication |
| **Geopy** | 2.4.1 | Geocoding |
| **Google Maps API** | 4.10.0 | Location services |

### External Services

- **OpenStreetMap Nominatim API** - Location search and geocoding
- **Google OAuth** - Social authentication (optional)
- **Google Maps API** - Navigation and directions (optional)

---

## 🏗️ System Architecture

### Component Structure

```
Drive-U/
├── Documentation/                    # Project documentation
│   ├── Abstract.pdf
│   ├── Problem Statement.pdf
│   ├── Solution.pdf
│   ├── System Architecture.pdf
│   └── Tech Stack.pdf
│
├── Prototype/
│   └── Drive-U/
│       ├── backend/                  # Python FastAPI backend
│       │   ├── app/
│       │   │   ├── models/           # Database models
│       │   │   ├── schemas/          # Pydantic schemas
│       │   │   ├── routes/           # API endpoints
│       │   │   ├── utils/            # Utility functions
│       │   │   ├── middleware/       # Middleware
│       │   │   ├── config.py         # Configuration
│       │   │   ├── database.py       # Database connection
│       │   │   └── main.py           # FastAPI app
│       │   ├── requirements.txt      # Python dependencies
│       │   └── README.md             # Backend documentation
│       │
│       ├── src/                      # React frontend
│       │   ├── components/
│       │   │   ├── common/           # Reusable components
│       │   │   ├── owner/            # Owner-specific components
│       │   │   └── driver/           # Driver-specific components
│       │   ├── pages/                # Page components
│       │   ├── services/             # API services
│       │   ├── styles/               # CSS files
│       │   └── utils/                # Utilities
│       │
│       ├── package.json              # Frontend dependencies
│       └── README.md                 # Frontend README
│
├── Logo.png
├── Header.png
└── README.md                         # This file
```

---

## 🚀 Installation & Setup

### Prerequisites

- **Node.js** (v14 or higher) - [Download](https://nodejs.org/)
- **Python** (3.10 or higher) - [Download](https://www.python.org/downloads/)
- **MongoDB** (6.0 or higher) - [Download](https://www.mongodb.com/try/download/community) (Optional - fallback in-memory DB available)
- **npm** or **yarn** - Comes with Node.js
- **pip** - Comes with Python

### Frontend Setup

1. **Navigate to the frontend directory:**
   ```bash
   cd Prototype/Drive-U
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm start
   ```

4. **Open your browser:**
   The app will automatically open at `http://localhost:3000`

### Backend Setup

1. **Navigate to the backend directory:**
   ```bash
   cd Prototype/Drive-U/backend
   ```

2. **Create a virtual environment:**
   ```bash
   # Windows
   python -m venv venv
   venv\Scripts\activate

   # Linux/Mac
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   ```bash
   # Copy the example file
   cp env.example .env

   # Edit .env with your configuration
   # Minimum required:
   # - SECRET_KEY (generate a random string)
   # - MONGODB_URL (or leave default for in-memory fallback)
   # - FRONTEND_URL (http://localhost:3000)
   ```

5. **Start MongoDB** (if using MongoDB):
   ```bash
   # Windows
   mongod

   # Linux/Mac
   sudo systemctl start mongod
   ```

6. **Run the backend server:**
   ```bash
   # Option 1: Using uvicorn directly
   uvicorn app.main:app --reload --port 8000

   # Option 2: Using the run script
   python run.py

   # Option 3: Using the main file
   python -m app.main
   ```

7. **Verify the backend is running:**
   - API: `http://localhost:8000`
   - Swagger UI: `http://localhost:8000/docs`
   - ReDoc: `http://localhost:8000/redoc`

### Environment Variables

Create a `.env` file in the `backend/` directory with the following variables:

```env
# Application
APP_NAME=DriveU API
APP_VERSION=1.0.0
DEBUG=True
API_PREFIX=/api/v1

# Server
HOST=0.0.0.0
PORT=8000

# Database
MONGODB_URL=mongodb://localhost:27017
DATABASE_NAME=driveu_db

# Security
SECRET_KEY=your-secret-key-here-change-this-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7

# Google OAuth (Optional)
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
GOOGLE_REDIRECT_URI=http://localhost:3000/auth/google/callback

# Google Maps (Optional)
GOOGLE_MAPS_API_KEY=your-google-maps-api-key

# CORS
FRONTEND_URL=http://localhost:3000
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:8000
```

---

## 📖 Usage Guide

### For Car Owners

1. **Register/Login:**
   - Visit the landing page
   - Click "Hire a Driver"
   - Sign up with email/password or use Google OAuth
   - Fill in car details (model, number, color, year)

2. **Book a Driver:**
   - Search for your destination using the search bar
   - Select an hourly plan (2h, 4h, 6h, 8h, 12h, or 24h)
   - View available drivers on the map
   - Click on a driver to see their profile
   - Confirm booking and receive OTP

3. **Manage Trips:**
   - View active trips in the dashboard
   - Copy or share OTP with the driver
   - Track trip status
   - View booking history

### For Drivers

1. **Register/Login:**
   - Visit the landing page
   - Click "Become a Driver"
   - Sign up with email/password
   - Provide license details and experience

2. **Accept Bookings:**
   - View nearby booking requests (< 5km)
   - Review booking details
   - Accept or deny requests
   - Navigate to pickup location

3. **Complete Trips:**
   - Enter OTP at pickup location
   - Navigate to destination
   - Complete trip
   - View earnings and ratings

---

## 📡 API Documentation

### Base URL
```
http://localhost:8000/api/v1
```

### Authentication Endpoints

#### Register User
```http
POST /auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "securepassword",
  "name": "John Doe",
  "phone": "+1234567890",
  "user_type": "owner" | "driver"
}
```

#### Login
```http
POST /auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "securepassword",
  "remember_me": true
}
```

#### Get Current User
```http
GET /auth/me
Authorization: Bearer <token>
```

### Booking Endpoints

#### Create Booking
```http
POST /bookings/
Authorization: Bearer <token>
Content-Type: application/json

{
  "pickup_location": {
    "latitude": 28.6139,
    "longitude": 77.2090,
    "address": "New Delhi, India"
  },
  "destination": {
    "latitude": 28.5355,
    "longitude": 77.3910,
    "address": "Gurgaon, India"
  },
  "duration_hours": 4,
  "driver_id": "driver_id_here"
}
```

#### Get Nearby Bookings (for drivers)
```http
GET /bookings/nearby?latitude=28.6139&longitude=77.2090&radius=5
Authorization: Bearer <token>
```

#### Accept Booking
```http
PUT /bookings/{booking_id}/accept
Authorization: Bearer <token>
```

#### Verify OTP
```http
POST /bookings/{booking_id}/verify-otp
Authorization: Bearer <token>
Content-Type: application/json

{
  "otp": "1234"
}
```

#### Complete Trip
```http
PUT /bookings/{booking_id}/complete
Authorization: Bearer <token>
```

### Location Endpoints

#### Search Locations
```http
POST /locations/search
Content-Type: application/json

{
  "query": "New Delhi"
}
```

#### Get Autocomplete Suggestions
```http
GET /locations/autocomplete?q=New
```

### User Endpoints

#### Get Available Drivers
```http
GET /users/drivers/available?latitude=28.6139&longitude=77.2090&radius=5
Authorization: Bearer <token>
```

#### Update Location
```http
PUT /users/location
Authorization: Bearer <token>
Content-Type: application/json

{
  "latitude": 28.6139,
  "longitude": 77.2090
}
```

### Interactive API Documentation

Once the backend is running, visit:
- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`

---

## 🎯 Features in Detail

### 1. Unlimited Location Search

- **Technology**: OpenStreetMap Nominatim API
- **Features**:
  - Search any location worldwide
  - Real-time autocomplete (300ms debounce)
  - "Choose on Map" interactive selection
  - Distance and ETA calculations
  - No hardcoded locations

### 2. OTP Verification System

- **Security**: 4-digit OTP with 10-minute expiry
- **Features**:
  - Auto-generated for each booking
  - Visible to owner in dashboard
  - Copy and share functionality
  - Driver verification at pickup
  - Secure trip start

### 3. Interactive Maps

- **Technology**: React Leaflet with OpenStreetMap tiles
- **Features**:
  - Real-time driver locations
  - 5km radius visualization
  - Click-to-select destinations
  - Route navigation
  - Custom markers and popups

### 4. Flexible Booking System

- **Hourly Plans**: 2h, 4h, 6h, 8h, 12h, 24h
- **Features**:
  - Visual plan selector
  - Dynamic fare calculation
  - Transparent pricing
  - Booking confirmation
  - Status tracking

### 5. Dual Authentication

- **For Owners**: Email/password + Google OAuth
- **For Drivers**: Email/password only
- **Features**:
  - JWT token-based auth
  - Remember me (30 days)
  - Secure password hashing
  - Session management

---

## 🔐 Security

### Implemented Security Features

- ✅ **JWT Authentication** - Secure token-based authentication
- ✅ **Password Hashing** - bcrypt with salt rounds
- ✅ **OTP Expiry** - 10-minute time-limited OTPs
- ✅ **CORS Configuration** - Restricted cross-origin requests
- ✅ **Input Validation** - Pydantic schemas for all inputs
- ✅ **XSS Protection** - React's built-in XSS protection
- ✅ **Protected Routes** - Authentication required for sensitive endpoints
- ✅ **Secure Headers** - CORS and security headers configured

### Security Best Practices

- Store sensitive data in environment variables
- Use HTTPS in production
- Implement rate limiting (recommended)
- Regular security audits
- Keep dependencies updated

---

## 🚢 Deployment

### Frontend Deployment

#### Build for Production
```bash
cd Prototype/Drive-U
npm run build
```

#### Deploy Options

**Vercel:**
```bash
npm install -g vercel
vercel
```

**Netlify:**
- Drag and drop the `build/` folder to Netlify
- Or connect GitHub repository for auto-deploy

**AWS S3 + CloudFront:**
```bash
aws s3 sync build/ s3://your-bucket-name
```

### Backend Deployment

#### Using Docker (Recommended)

Create a `Dockerfile`:
```dockerfile
FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Build and run:
```bash
docker build -t driveu-backend .
docker run -p 8000:8000 driveu-backend
```

#### Cloud Platforms

**Heroku:**
```bash
heroku create driveu-api
git push heroku main
```

**Railway:**
- Connect GitHub repository
- Auto-deploy on push

**AWS EC2:**
- Setup EC2 instance
- Install dependencies
- Use PM2 or systemd for process management

**DigitalOcean App Platform:**
- Connect repository
- Configure environment variables
- Deploy

### Environment Variables for Production

Ensure all production environment variables are set:
- `DEBUG=False`
- `SECRET_KEY` (strong, random string)
- `MONGODB_URL` (production database)
- `ALLOWED_ORIGINS` (production frontend URL)
- `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` (if using OAuth)

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch:**
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes**
4. **Test thoroughly**
5. **Commit with clear messages:**
   ```bash
   git commit -m "Add: Description of your feature"
   ```
6. **Push to your fork:**
   ```bash
   git push origin feature/your-feature-name
   ```
7. **Create a Pull Request**

### Code Style

- **Frontend**: Follow React best practices, use functional components
- **Backend**: Follow PEP 8 Python style guide
- **Commits**: Use conventional commit messages
- **Documentation**: Update README and code comments

---

## 📄 License

This project is proprietary software. All rights reserved.

For licensing inquiries, please contact the project maintainers.

---

## 🆘 Support

### Documentation

- **Frontend README**: `Prototype/Drive-U/README.md`
- **Backend README**: `Prototype/Drive-U/backend/README.md`
- **Setup Guide**: `Prototype/Drive-U/SETUP_GUIDE.md`
- **Getting Started**: `Prototype/Drive-U/GETTING_STARTED.md`
- **Project Analysis**: `Prototype/Drive-U/PROJECT_ANALYSIS_AND_OVERVIEW.md`

### Troubleshooting

#### Frontend Issues

**Maps not showing?**
- Check Leaflet CSS is loaded in `public/index.html`
- Verify `react-leaflet` is installed
- Check browser console for errors

**Port 3000 already in use?**
```bash
PORT=3001 npm start
```

**Build errors?**
```bash
rm -rf node_modules package-lock.json
npm install
```

#### Backend Issues

**MongoDB connection failed?**
- The app uses an in-memory fallback database
- For MongoDB, ensure it's running: `mongod`
- Check `MONGODB_URL` in `.env`

**Import errors?**
```bash
pip install -r requirements.txt
```

**Port 8000 already in use?**
```bash
uvicorn app.main:app --port 8001
```

### Getting Help

1. Check the documentation files
2. Review the API documentation at `/docs`
3. Check browser/terminal console for errors
4. Review the code comments
5. Open an issue on the repository

---

## 📊 Project Statistics

- **Total Components**: 16+
- **Total Pages**: 4
- **API Endpoints**: 15+
- **Database Models**: 3
- **Lines of Code**: ~5,000+
- **Development Status**: Production-ready MVP

---

## 🎯 Roadmap

### Planned Features

- [ ] Payment gateway integration (Razorpay/Stripe)
- [ ] SMS notifications (Twilio)
- [ ] Push notifications (Web Push API)
- [ ] Real-time chat between owner and driver
- [ ] Advanced analytics dashboard
- [ ] Driver rating submission
- [ ] Trip cancellation and refunds
- [ ] Multi-language support
- [ ] Mobile apps (React Native)
- [ ] Advanced route optimization

### Future Enhancements

- [ ] AI-powered driver matching
- [ ] Predictive demand analytics
- [ ] Loyalty program
- [ ] Referral system
- [ ] Corporate accounts
- [ ] Fleet management for multiple cars

---

## 🏆 Acknowledgments

- **OpenStreetMap** - For location data and Nominatim API
- **Leaflet** - For interactive maps
- **FastAPI** - For the excellent web framework
- **React** - For the powerful UI library

---

## 📞 Contact

For questions, suggestions, or support:

- **Project Repository**: [GitHub Repository](https://github.com/SairajJadhav08/DriveU---Effortless-Reliable-Personal-Mobility-Access)
- **Documentation**: See `Documentation/` folder
- **Issues**: Open an issue on GitHub

---

## 🎉 Thank You!

Thank you for using DriveU! We hope this platform helps connect car owners with professional drivers seamlessly.

**Built with ❤️ for seamless driver-owner connections**

---

<div align="center">

![DriveU Platform](https://github.com/user-attachments/assets/7c07e110-4efe-4cb2-93cd-b6ce9a22ae40)

*Last Updated: 2025*  
*Version: 1.0.0*

</div>
