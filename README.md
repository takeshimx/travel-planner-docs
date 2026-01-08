# 🌴 Travel Planner App

A comprehensive travel planning and expense management application built with modern web technologies. Manage your trips, track expenses, organize bookings, and analyze travel costs all in one place.

[日本語版 README](./README_JP.md)

## 🚀 Tech Stack

### Frontend
- **React 18** with TypeScript
- **Vite** for fast development and optimized builds
- **React Router v7** for navigation
- **Tailwind CSS** for responsive UI design
- **Framer Motion** for smooth animations
- **React Dropzone** for file uploads

### Backend
- **FastAPI** (Python) for REST API
- **Firebase Firestore** for real-time database
- **Firebase Authentication** for user management
- **Google BigQuery** for analytics and historical data
- **Gmail API** for automatic booking confirmation extraction
- **Google Gemini 2.5 Flash** for AI analysis
- **Firecrawl SDK** for web scraping
- **Tavily Search API** for hotel search

## 🎯 Key Features

### 🗺️ Trip Management
- **Create & Organize Trips**: Set destinations, dates, and budgets
- **Multiple Destinations**: Track complex itineraries
- **Status Management**: Planned, In Progress, Completed, Cancelled
- **Budget Planning**: Set and monitor trip budgets

### 💰 Expense Tracking
- **Real-time Expense Recording**: Add expenses on the go
- **Category Management**: Food, Transport, Accommodation, Activities, Shopping, Other
- **Currency Support**: Track multiple currencies with automatic conversion
- **Receipt Upload**: Attach photos and documents
- **Budget Monitoring**: Track spending against trip budgets

### 📧 Automated Booking Management
- **Gmail Integration**: Automatically extract booking confirmations from emails
  - Flight bookings
  - Hotel reservations
  - Car rentals
  - Activity bookings
- **AI-Powered Parsing**: Automatic extraction of booking details
- **Review Before Approval**: Verify and edit auto-extracted bookings
- **Manual Entry**: Add bookings manually when needed

### 🤖 AI-Powered Hotel Recommendation System (NEW)
- **Agentic AI Implementation**: Autonomous decision-making without LangChain
- **Multi-Source Data Integration**: Combines Google Maps + Booking.com ratings
- **Fake Review Detection**: Statistical analysis and AI-powered trust scoring (4-level system)
- **Personalized Recommendations**: Analysis based on user preferences (quietness, cleanliness, location, breakfast, value)
- **AI Reasoning Visualization**: View agent's decision-making steps
- **Web Scraping**: Accurate Booking.com data via Firecrawl SDK
- **Real-Time Analysis**: Fast review analysis with Gemini 2.5 Flash

### 📊 Analytics & Insights
- **Spending Patterns**: Visualize expenses by category, date, and trip
- **Budget vs Actual**: Compare planned budgets with actual spending
- **Historical Analysis**: Analyze past trips with BigQuery
- **Trend Visualization**: Interactive charts and graphs

### 🔐 Security & Authentication
- **Firebase Authentication**: Secure user authentication
- **Email Whitelist**: Email-based access control
- **Data Privacy**: User-specific data isolation
- **Secure APIs**: Protected endpoints with authentication middleware

## 🏗️ Architecture

```
Frontend (React + Vite)  Backend (FastAPI)      Database
┌─────────────────┐          ┌──────────────────┐       ┌─────────────────────┐
│ - React/TypeScript│         │ - REST API       │       │ Firestore           │
│ - Vite Build    │          │ - Gmail API      │       │ - Trip Data         │
│ - Tailwind CSS  │          │ - AI Analysis    │       │ - Expense Data      │
│ - State Mgmt    │          │ - Business Logic │       │ - Booking Data      │
└─────────────────┘          └──────────────────┘       └─────────────────────┘
        │                            │                            │
        └────────────────────────────┼────────────────────────────┘
                                     │
                         ┌──────────────────────┐
                         │ Google Cloud         │
                         │ - Firebase Auth      │
                         │ - BigQuery Analytics │
                         │ - Gmail API          │
                         │ - Gemini AI          │
                         └──────────────────────┘
```

## 📁 Project Structure

```
travel-planner-app/
├── frontend/                    # React Frontend
│   ├── src/
│   │   ├── components/         # Reusable components
│   │   │   ├── common/        # Buttons, cards, modals
│   │   │   ├── trip/          # Trip-related components
│   │   │   ├── budget/        # Expense & budget components
│   │   │   ├── timeline/      # Timeline view
│   │   │   ├── booking/       # Booking management
│   │   │   └── hotel/         # AI hotel recommendation
│   │   ├── pages/             # Page components
│   │   ├── hooks/             # Custom React hooks
│   │   ├── services/          # API clients
│   │   ├── types/             # TypeScript type definitions
│   │   └── utils/             # Utility functions
│   └── package.json
│
├── backend/                     # FastAPI Backend
│   ├── app/
│   │   ├── main.py            # FastAPI application
│   │   ├── models/            # Pydantic models
│   │   ├── routers/           # API endpoints
│   │   ├── services/          # Business logic
│   │   │   ├── firebase.py   # Firestore operations
│   │   │   ├── gmail.py      # Gmail API integration
│   │   │   ├── bigquery.py   # Analytics queries
│   │   │   ├── hotel_agent.py      # Agentic AI core
│   │   │   ├── gemini_service.py   # AI analysis
│   │   │   ├── firecrawl_service.py # Web scraping
│   │   │   └── fake_review_detector.py
│   │   └── utils/             # Helper functions
│   ├── requirements.txt
│   └── Dockerfile
│
└── PROJECT_PLAN.md             # Complete implementation guide
```

## 🛠️ Installation & Setup

### Prerequisites
- Node.js 18+
- Python 3.9+
- Firebase project with Firestore and Authentication enabled
- Google Cloud project with BigQuery and Gmail API enabled
- API Keys: Google Maps, Gemini, Tavily, Firecrawl

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Frontend will be available at `http://localhost:5173`

### Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Edit .env file with your credentials

# Run development server
uvicorn app.main:app --reload --port 8000
```

Backend API will be available at `http://localhost:8000`

### Environment Variables

#### Frontend (.env)
```env
VITE_API_URL=http://localhost:8000
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
```

#### Backend (.env)
```env
GOOGLE_CLOUD_PROJECT=your_gcp_project_id
BIGQUERY_DATASET=travel_analytics
FIREBASE_CREDENTIALS=./serviceAccountKey.json
GMAIL_CREDENTIALS=./credentials.json
GEMINI_API_KEY=your_gemini_api_key
FIRECRAWL_API_KEY=your_firecrawl_api_key
TAVILY_API_KEY=your_tavily_api_key
GOOGLE_MAPS_API_KEY=your_google_maps_api_key
```

## 📱 Usage

1. **Sign In**: Authenticate with your Google account
2. **Create a Trip**: Set destination, dates, and budget
3. **Track Expenses**: Add expenses during your trip
4. **Import Bookings**: Forward booking confirmation emails for automatic extraction
5. **Search Hotels**: Use AI-powered hotel recommendations
6. **Review & Approve**: Check auto-extracted bookings in pending section
7. **Analyze**: View spending patterns and budget adherence

## 🔧 Technical Highlights

### Frontend Engineering
- **Type Safety**: Full TypeScript implementation with strict typing
- **Modern Tooling**: Vite for ultra-fast development
- **Responsive Design**: Mobile-first approach with Tailwind CSS
- **Performance**: Optimized builds and lazy loading
- **Animations**: Smooth transitions with Framer Motion

### Backend Engineering
- **RESTful API**: Structured endpoints with proper HTTP methods
- **Data Validation**: Pydantic models for request/response validation
- **Gmail Integration**: OAuth2 authentication and message parsing
- **AI Analysis**: Structured data extraction from unstructured emails
- **Agentic AI**: Autonomous hotel analysis without LangChain
- **Error Handling**: Comprehensive error handling and logging

### Database Design
- **Firestore Collections**:
  - `trips`: Trip metadata and planning
  - `expenses`: Real-time expense tracking
  - `bookings`: Booking confirmations and details
  - `users`: User profiles and settings
- **BigQuery Tables**:
  - `historical_trips`: Archived trip data
  - `expense_analytics`: Aggregated spending analysis
  - `booking_patterns`: Travel trend analysis

## 🎯 Demonstrated Skills

- **Full-Stack Development**: End-to-end application development
- **Modern Web Technologies**: React, TypeScript, Vite, Tailwind CSS
- **Backend Development**: Python, FastAPI, RESTful API design
- **Cloud Services**: Firebase, Google Cloud Platform, BigQuery
- **Email Integration**: Gmail API, OAuth2, automated parsing
- **AI Integration**: Structured data extraction from text
- **Agentic AI Implementation**: Building autonomous AI agents without LangChain
- **Multi-Source Data Integration**: Combining multiple APIs with reliability validation
- **Web Scraping**: Dynamic content extraction with Firecrawl SDK
- **Statistical Analysis**: Fake review detection with NumPy/SciPy
- **Database Design**: NoSQL (Firestore) and SQL (BigQuery) modeling
- **API Design**: RESTful architecture and documentation
- **DevOps**: Containerization with Docker

## 📊 Development Status

See [PROJECT_PLAN.md](./PROJECT_PLAN.md) for detailed implementation roadmap and progress.

### Current Status
- ✅ Frontend foundation (React + Vite + Tailwind)
- ✅ Backend foundation (FastAPI + Firestore)
- ✅ Gmail integration and booking extraction
- ✅ Trip management
- ✅ Expense tracking
- ✅ AI-Powered Hotel Recommendation System (Agentic AI implementation)
- 🚧 Analytics dashboard
- 📋 Deployment pipeline

## 🚀 Deployment

### Frontend (Firebase Hosting)
```bash
cd frontend
npm run build
firebase deploy --only hosting
```

### Backend (Cloud Run)
```bash
cd backend
gcloud run deploy travel-planner-api \
  --source . \
  --region asia-northeast1 \
  --allow-unauthenticated
```

## 📝 License

This is a personal project developed to demonstrate full-stack development capabilities, cloud integration, and modern web development best practices.

---

**Note**: This project showcases modern web development practices including React 18, TypeScript, FastAPI, Firebase, BigQuery, Gmail API integration, and Agentic AI implementation.
