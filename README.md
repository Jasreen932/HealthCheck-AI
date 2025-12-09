# HealthChecker-AI 

A full-stack web application for healthcare symptom checking with AI-powered analysis, patient management, medical report analysis, X-ray image analysis, and secure authentication featuring a modern purple glassmorphism UI.

## 🚀 Features

- **User Authentication**: Secure registration and login with JWT tokens
- **Patient Management**: Add, view, and manage patient records
- **AI Symptom Checker**: Intelligent symptom analysis using Hugging Face AI models
- **Medical Report Analysis**: Upload and analyze text-based medical reports with AI
- **X-Ray Image Analysis**: Upload X-ray images for AI-powered diagnostic insights
- **Dashboard**: Overview of recent activities and statistics
- **Modern Purple UI**: Glassmorphism design with purple theme and smooth animations
- **Responsive Design**: Modern UI that works on all devices
- **RESTful API**: Clean and scalable backend architecture

## 🛠️ Tech Stack

### Backend
- **Node.js** & **Express.js** - Server framework
- **MongoDB** - Database (MongoDB Atlas)
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication
- **bcryptjs** - Password hashing
- **Helmet** - Security headers
- **Morgan** - HTTP request logger
- **Axios** - HTTP client for AI API calls
- **Multer** - File upload handling for X-ray images

### Frontend
- **React 18** - UI library
- **React Router v6** - Navigation
- **Axios** - API communication
- **Context API** - State management
- **CSS3** - Modern purple glassmorphism styling with animations

### AI Integration
- **Hugging Face API** - AI-powered analysis
- **Llama 3.1 70B Instruct** - Advanced language model for medical insights
- **Vision Models** - X-ray image analysis capabilities
- **Multi-modal AI** - Text and image processing

## 📁 Project Structure

```
├── backend/
│   ├── config/
│   │   └── database.js          # MongoDB connection
│   ├── controllers/
│   │   ├── authController.js    # Authentication logic
│   │   ├── patientController.js # Patient CRUD operations
│   │   ├── reportController.js  # Medical report & X-ray analysis
│   │   └── symptomController.js # Symptom checker logic
│   ├── middleware/
│   │   └── auth.js              # JWT verification
│   ├── models/
│   │   ├── User.js              # User schema
│   │   ├── Patient.js           # Patient schema
│   │   ├── SymptomQuery.js      # Symptom query schema
│   │   └── MedicalReport.js     # Medical report schema
│   ├── routes/
│   │   ├── auth.js              # Auth routes
│   │   ├── patients.js          # Patient routes
│   │   ├── reports.js           # Report analysis routes
│   │   └── symptoms.js          # Symptom routes
│   ├── utils/
│   │   └── aiService.js         # Hugging Face API integration (text & vision)
│   ├── .env                     # Environment variables
│   ├── package.json
│   └── server.js                # Entry point
│
├── frontend/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/
│   │   │   ├── Auth/
│   │   │   │   ├── Login.js
│   │   │   │   ├── Register.js
│   │   │   │   ├── PrivateRoute.js
│   │   │   │   └── Auth.css         # Purple glassmorphism auth styling
│   │   │   └── Layout/
│   │   │       ├── Header.js
│   │   │       ├── Header.css
│   │   │       ├── Sidebar.js
│   │   │       ├── Sidebar.css
│   │   │       ├── Layout.js
│   │   │       └── Layout.css
│   │   ├── context/
│   │   │   └── AuthContext.js   # Authentication context
│   │   ├── pages/
│   │   │   ├── LoginPage.js
│   │   │   ├── RegisterPage.js
│   │   │   ├── DashboardPage.js
│   │   │   ├── DashboardPage.css
│   │   │   ├── PatientsPage.js
│   │   │   ├── PatientsPage.css
│   │   │   ├── ReportsPage.js        # Medical report & X-ray analysis
│   │   │   ├── ReportsPage.css
│   │   │   ├── SymptomCheckerPage.js
│   │   │   └── SymptomCheckerPage.css
│   │   ├── services/
│   │   │   ├── api.js           # Axios instance
│   │   │   └── auth.js          # Auth service
│   │   ├── App.js
│   │   ├── index.js
│   │   └── index.css
│   ├── .env
│   └── package.json
│
├── setup.ps1                    # Automated setup script
└── README.md                    # This file
```

## 🚦 Getting Started

### Prerequisites

- **Node.js** (v14 or higher)
- **npm** or **yarn**
- **MongoDB Atlas** account (or local MongoDB)
- **Hugging Face API** key

### Installation

#### 1. Clone the Repository

```bash
git clone <repository-url>
cd un
```

#### 2. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Create .env file
# Copy the following and update with your credentials:
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
AI_API_KEY=your_huggingface_api_key
HF_API_KEY=your_huggingface_api_key
AI_MODEL=meta-llama/Llama-3.1-70B-Instruct
AI_VISION_MODEL=meta-llama/Llama-3.2-11B-Vision-Instruct
AI_VISION_API_URL=https://api-inference.huggingface.co/models/meta-llama/Llama-3.2-11B-Vision-Instruct
NODE_ENV=development

# Start the server
npm start

# For development with auto-reload
npm run dev
```

The backend will run on **http://localhost:5000**

#### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Create .env file (optional)
REACT_APP_API_URL=http://localhost:5000/api

# Start the development server
npm start
```

The frontend will run on **http://localhost:3000**

### Quick Setup (Windows PowerShell)

Run the automated setup script:

```powershell
.\setup.ps1
```

This will:
- Install backend dependencies
- Install frontend dependencies
- Start both servers concurrently

## 🔧 Configuration

### Backend Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `PORT` | Backend server port | Yes |
| `MONGODB_URI` | MongoDB connection string | Yes |
| `JWT_SECRET` | Secret key for JWT signing | Yes |
| `AI_API_KEY` | Hugging Face API key | Yes |
| `HF_API_KEY` | Hugging Face API key (alternative) | Yes |
| `AI_MODEL` | Text analysis AI model | Yes |
| `AI_VISION_MODEL` | X-ray vision analysis model | No |
| `AI_VISION_API_URL` | Vision model API endpoint | No |
| `NODE_ENV` | Environment (development/production) | No |

### Frontend Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `REACT_APP_API_URL` | Backend API URL | http://localhost:5000/api |

## 📡 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user (protected)

### Patients
- `GET /api/patients` - Get all patients (protected)
- `GET /api/patients/:id` - Get patient by ID (protected)
- `POST /api/patients` - Create new patient (protected)
- `PUT /api/patients/:id` - Update patient (protected)
- `DELETE /api/patients/:id` - Delete patient (protected)

### Symptoms
- `POST /api/symptoms/check` - Analyze symptoms with AI (protected)
- `GET /api/symptoms/history` - Get symptom check history (protected)
- `GET /api/symptoms/history/:id` - Get specific symptom check (protected)

### Medical Reports
- `GET /api/reports` - Get all medical reports (protected)
- `GET /api/reports/:id` - Get report by ID (protected)
- `POST /api/reports` - Create/analyze text medical report (protected)
- `POST /api/reports/xray` - Upload and analyze X-ray image (protected)
- `PUT /api/reports/:id` - Update report (protected)
- `DELETE /api/reports/:id` - Delete report (protected)

### Health
- `GET /api/health` - Health check endpoint

## 🎨 Usage

1. **Register/Login**: Create an account or login with existing credentials using the modern purple glassmorphism interface
2. **Dashboard**: View overview of your activities and statistics with purple-themed cards
3. **Patients**: Manage patient records (add, view, edit, delete) with intuitive UI
4. **Symptom Checker**: Enter symptoms and get AI-powered analysis using Llama 3.1 70B
5. **Report Analysis**: Upload text medical reports for AI analysis and insights
6. **X-Ray Analysis**: Upload X-ray images for AI-powered diagnostic analysis
7. **Navigation**: Use the purple-themed header navigation to move between sections

## 🔐 Security Features

- Password hashing with bcryptjs
- JWT-based authentication
- Protected API routes with middleware
- Helmet.js for security headers
- CORS configuration
- Input validation
- Secure file upload handling with Multer
- Memory storage for X-ray image processing

## 🧪 Testing

```bash
# Backend tests
cd backend
npm test

# Frontend tests
cd frontend
npm test
```

## 📦 Building for Production

### Backend

```bash
cd backend
NODE_ENV=production npm start
```

### Frontend

```bash
cd frontend
npm run build
```

The optimized production build will be in the `build/` directory.


## 📝 License

This project is licensed under the ISC License.

**Happy Coding! 🚀**
