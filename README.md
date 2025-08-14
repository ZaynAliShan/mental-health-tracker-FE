# Mental Health Tracking Frontend

A modern React-based frontend application for tracking and visualizing mental health metrics, mood patterns, and wellness data. This responsive web application provides an intuitive interface for users to log their daily mental health data and view comprehensive analytics and trends.

## 🎯 Overview

This frontend application is designed to provide users with an easy-to-use interface for tracking their mental health journey. Users can log daily metrics including mood, anxiety levels, sleep patterns, stress levels, and physical activity. The application features real-time data updates, interactive charts, and comprehensive trend analysis to help users understand patterns in their mental wellness.

## 🏗️ Tech Stack

- **Framework**: React 19.1.0 with functional components and hooks
- **Routing**: React Router DOM 7.5.0
- **UI Framework**: React Bootstrap 2.10.9 with Bootstrap 5.3.5
- **Charts**: Chart.js 4.4.8 with React-ChartJS-2 5.3.0
- **Animations**: Framer Motion 12.6.3
- **HTTP Client**: Axios 1.8.4
- **Real-time Communication**: Socket.IO Client 4.8.1
- **Authentication**: JWT with jwt-decode 4.0.0
- **Notifications**: React Toastify 11.0.5
- **Date Handling**: date-fns 4.1.0
- **Icons**: React Icons 5.5.0

## 📁 Directory Structure

```
frontend/
├── public/
│   ├── index.html          # Main HTML template
│   ├── favicon.ico         # Application favicon
│   ├── manifest.json       # PWA manifest
│   └── robots.txt          # SEO robots file
├── src/
│   ├── components/
│   │   ├── AnxietyChart.jsx    # Anxiety level visualization
│   │   ├── AuthSuccess.jsx     # OAuth success handler
│   │   ├── LoginForm.jsx       # User authentication form
│   │   ├── MoodChart.jsx       # Mood trend visualization
│   │   ├── Navbar.jsx          # Navigation component
│   │   ├── PrivateRoute.jsx    # Protected route wrapper
│   │   └── SleepChart.jsx      # Sleep pattern visualization
│   ├── contexts/
│   │   └── AuthContext.jsx     # Authentication state management
│   ├── pages/
│   │   ├── DailyLogForm.jsx    # Daily log entry form
│   │   ├── Login.jsx           # Login page
│   │   └── Trends.jsx          # Analytics and trends page
│   ├── services/
│   │   ├── api.js              # HTTP API client
│   │   ├── auth.js             # Authentication utilities
│   │   └── websocket.js        # Real-time communication
│   ├── utils/                  # Utility functions
│   ├── App.js                  # Main application component
│   ├── index.js                # Application entry point
│   └── styles.css              # Global styles
├── package.json                # Dependencies and scripts
└── README.md                   # This file
```

## 🚀 Key Features

### User Authentication
- **JWT-based authentication** with secure token management
- **Google OAuth 2.0 integration** for social login
- **Protected routes** with automatic redirection
- **Persistent login state** across browser sessions
- **Secure logout** with token cleanup

### Daily Logging Interface
- **Comprehensive form** for daily mental health metrics
- **Mood rating** (1-5 scale) with intuitive interface
- **Anxiety level tracking** (1-5 scale)
- **Sleep monitoring** (hours, quality, disturbances)
- **Stress level assessment** (1-5 scale)
- **Physical activity tracking** (type and duration)
- **Social interaction monitoring** (0-5 scale)
- **Symptom logging** for depression and anxiety
- **Personal notes** for reflections and observations

### Data Visualization & Analytics
- **Interactive charts** using Chart.js
- **Mood trend analysis** with time-based filtering
- **Anxiety level patterns** visualization
- **Sleep quality tracking** with detailed metrics
- **Multi-timeframe analysis** (week, month, year)
- **Real-time data updates** via WebSocket connections
- **Responsive design** for all device sizes

### Real-time Features
- **Live data synchronization** with backend
- **Automatic chart updates** when new data is added
- **WebSocket connection management** with reconnection
- **Real-time notifications** for data updates
- **Connection status indicators**

### User Experience
- **Responsive design** optimized for mobile and desktop
- **Intuitive navigation** with clear user flows
- **Loading states** and error handling
- **Toast notifications** for user feedback
- **Smooth animations** with Framer Motion
- **Accessible interface** with proper ARIA labels

## 📚 Main Libraries & Dependencies

### Core React Ecosystem
- **react**: Core React library
- **react-dom**: DOM rendering for React
- **react-router-dom**: Client-side routing
- **react-scripts**: Create React App build tools

### UI & Styling
- **react-bootstrap**: Bootstrap components for React
- **bootstrap**: CSS framework for responsive design
- **react-icons**: Icon library for React
- **framer-motion**: Animation library for smooth transitions

### Data Visualization
- **chart.js**: Charting library for data visualization
- **react-chartjs-2**: React wrapper for Chart.js

### HTTP & Real-time Communication
- **axios**: HTTP client for API requests
- **socket.io-client**: WebSocket client for real-time features

### Authentication & Security
- **jwt-decode**: JWT token decoding utility

### Utilities
- **date-fns**: Date manipulation and formatting
- **react-toastify**: Toast notification system

### Development & Testing
- **@testing-library/react**: React testing utilities
- **@testing-library/jest-dom**: Jest DOM matchers
- **@testing-library/user-event**: User interaction testing
- **web-vitals**: Performance monitoring

## 🔧 Environment Setup

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Start development server**:
   ```bash
   npm start
   ```

3. **Build for production**:
   ```bash
   npm run build
   ```

4. **Run tests**:
   ```bash
   npm test
   ```

## 🛠️ Available Scripts

- `npm start` - Start development server (runs on http://localhost:3000)
- `npm run build` - Build production-ready application
- `npm test` - Run test suite with Jest
- `npm run eject` - Eject from Create React App (irreversible)

## 🎨 User Interface

### Main Pages
- **Login Page**: User authentication with Google OAuth
- **Daily Log Form**: Comprehensive mental health data entry
- **Trends Page**: Interactive charts and analytics dashboard
- **Navigation**: Responsive navbar with user authentication state

### Key Components
- **MoodChart**: Line chart showing mood trends over time
- **AnxietyChart**: Bar chart displaying anxiety level patterns
- **SleepChart**: Multi-metric sleep quality visualization
- **LoginForm**: Secure authentication interface
- **PrivateRoute**: Route protection for authenticated users

## 🔌 API Integration

### HTTP API Client
- **Base URL configuration** for backend communication
- **Automatic token attachment** for authenticated requests
- **Error handling** with user-friendly messages
- **Request/response interceptors** for consistent behavior

### WebSocket Integration
- **Real-time data synchronization** with backend
- **Automatic reconnection** on connection loss
- **User-specific subscriptions** for personalized updates
- **Connection status monitoring**

## 📱 Responsive Design

The application is fully responsive and optimized for:
- **Desktop computers** (1200px and above)
- **Tablets** (768px to 1199px)
- **Mobile phones** (320px to 767px)

### Mobile-First Features
- **Touch-friendly interface** with appropriate button sizes
- **Swipe gestures** for chart navigation
- **Optimized form layouts** for mobile input
- **Responsive charts** that adapt to screen size

## 🔒 Security Features

- **JWT token management** with automatic refresh
- **Protected routes** requiring authentication
- **Secure API communication** with HTTPS support
- **Input validation** on all forms
- **XSS protection** through React's built-in sanitization
- **CSRF protection** via same-origin policy

## 🎯 Performance Optimizations

- **Code splitting** with React.lazy for route-based splitting
- **Memoization** with React.memo and useMemo
- **Efficient re-rendering** with proper dependency arrays
- **Optimized bundle size** with tree shaking
- **Lazy loading** for chart components
- **WebSocket connection pooling** for efficient real-time updates

## 🧪 Testing

The application includes comprehensive testing setup:
- **Unit tests** for individual components
- **Integration tests** for user workflows
- **Mock API responses** for consistent testing
- **Accessibility testing** with jest-axe
- **Visual regression testing** capabilities

## 🚀 Deployment

### Production Build
```bash
npm run build
```

### Environment Variables
- `REACT_APP_API_URL`: Backend API base URL
- `REACT_APP_GOOGLE_CLIENT_ID`: Google OAuth client ID
- `REACT_APP_SOCKET_URL`: WebSocket server URL

### Deployment Platforms
- **Netlify**: Static site hosting with continuous deployment
- **Vercel**: React-optimized hosting platform
- **AWS S3 + CloudFront**: Scalable static hosting
- **GitHub Pages**: Free hosting for open source projects

## 🤝 Contributing

When contributing to this project:
1. Follow React best practices and hooks patterns
2. Maintain responsive design principles
3. Add proper error handling and loading states
4. Include accessibility features (ARIA labels, keyboard navigation)
5. Write tests for new components and features
6. Ensure WebSocket functionality works correctly
7. Test on multiple devices and browsers

## 📝 License

This project is a mental health tracking application frontend service.
