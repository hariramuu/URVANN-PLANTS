# 🌱 Mini Plant Store

A full-stack web application for managing and showcasing a plant catalog. Built with React (frontend), Node.js/Express (backend), and MongoDB (database).

## ✨ Features

### Frontend (React + Vite)
- **Plant Catalog**: Beautiful grid layout displaying plants with images, names, prices, and categories
- **Advanced Search**: Search plants by name, category, or description with real-time filtering
- **Category Filtering**: Filter plants by categories (Indoor, Outdoor, Succulent, Air Purifying, Home Decor)
- **Availability Filter**: Filter by stock availability (In Stock / Out of Stock)
- **Admin Panel**: Add new plants with form validation and error handling
- **Responsive Design**: Mobile-first design that works perfectly on all devices
- **Plant Details Modal**: Detailed view of individual plants with full information
- **Modern UI**: Clean, professional design with smooth animations and hover effects

### Backend (Node.js + Express + MongoDB)
- **RESTful API**: Complete CRUD operations for plant management
- **Search & Filtering**: Server-side search and filtering capabilities
- **Input Validation**: Comprehensive validation using express-validator
- **Error Handling**: Robust error handling with meaningful error messages
- **MongoDB Integration**: Mongoose ODM for database operations
- **CORS Support**: Cross-origin resource sharing enabled for frontend integration

### Database (MongoDB)
- **Plant Model**: Complete plant schema with name, price, categories, availability, description, and images
- **Text Indexing**: Full-text search capabilities across multiple fields
- **Data Validation**: Schema-level validation for data integrity
- **Seed Data**: 50+ realistic plant entries with categories and descriptions

## 🚀 Quick Start

### Prerequisites
- Node.js (v16+)
- MongoDB (local or cloud instance)
- npm or yarn

### Backend Setup

1. **Navigate to backend directory**
   ```bash
   cd backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   ```bash
   # Copy environment template
   cp .env.example .env
   
   # Edit .env with your MongoDB connection string
   # MONGODB_URI=mongodb://localhost:27017/plantstore
   # PORT=5000
   ```

4. **Seed the database**
   ```bash
   npm run seed
   ```

5. **Start the backend server**
   ```bash
   # Development mode
   npm run dev
   
   # Production mode
   npm start
   ```

   Server will run on `http://localhost:5000`

### Frontend Setup

1. **Install dependencies** (from root directory)
   ```bash
   npm install
   ```

2. **Environment Setup**
   ```bash
   # Create .env file in root directory
   echo "VITE_API_URL=http://localhost:5000/api" > .env
   ```

3. **Start the frontend development server**
   ```bash
   npm run dev
   ```

   Frontend will run on `http://localhost:5173`

## 📡 API Endpoints

### Plants
- `GET /api/plants` - Get all plants (with optional search and filter query parameters)
  - Query params: `search`, `category`, `availability`
- `GET /api/plants/:id` - Get single plant by ID
- `POST /api/plants` - Add new plant (requires validation)
- `PUT /api/plants/:id` - Update plant by ID
- `DELETE /api/plants/:id` - Delete plant by ID

### Health Check
- `GET /api/health` - API health status

## 🛠️ Technology Stack

### Frontend
- **React 18** - UI framework
- **Vite** - Build tool and development server
- **Tailwind CSS** - Utility-first CSS framework
- **Lucide React** - Icon library
- **JavaScript (ES6+)** - Programming language

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB ODM
- **express-validator** - Input validation
- **CORS** - Cross-origin support
- **dotenv** - Environment variable management

## 📱 Responsive Design

The application is fully responsive with carefully designed breakpoints:
- **Mobile**: < 768px (single column layout)
- **Tablet**: 768px - 1024px (two column layout)
- **Desktop**: > 1024px (three+ column layout)

## 🎨 Design Features

- **Color Palette**: Nature-inspired with emerald primary, sage secondary, and amber accents
- **Typography**: Clear hierarchy with readable fonts and appropriate spacing
- **Animations**: Smooth transitions and hover effects throughout
- **Accessibility**: Proper contrast ratios and keyboard navigation support
- **Loading States**: Skeleton screens and spinners for better UX

## 🚀 Deployment

### Backend Deployment (Render/Heroku/Railway)

1. **Environment Variables**
   ```
   MONGODB_URI=your_mongodb_connection_string
   PORT=5000
   NODE_ENV=production
   ```

2. **Build Command**: `npm install`
3. **Start Command**: `npm start`

### Frontend Deployment (Vercel/Netlify)

1. **Build Command**: `npm run build`
2. **Output Directory**: `dist`
3. **Environment Variables**:
   ```
   VITE_API_URL=your_backend_url/api
   ```

## 📝 Project Structure

```
plant-store/
├── backend/
│   ├── config/
│   │   └── db.js                 # MongoDB connection
│   ├── models/
│   │   └── Plant.js              # Plant schema/model
│   ├── routes/
│   │   └── plants.js             # Plant API routes
│   ├── seed.js                   # Database seeding script
│   ├── server.js                 # Express server setup
│   ├── package.json              # Backend dependencies
│   └── .env.example              # Environment template
├── src/
│   ├── components/
│   │   ├── Header.jsx            # Navigation header
│   │   ├── PlantCard.jsx         # Individual plant display
│   │   ├── SearchAndFilter.jsx   # Search and filtering
│   │   ├── PlantForm.jsx         # Add plant form
│   │   ├── PlantModal.jsx        # Plant details modal
│   │   ├── LoadingSpinner.jsx    # Loading component
│   │   └── ErrorMessage.jsx      # Error display
│   ├── utils/
│   │   └── api.js                # API client
│   ├── App.tsx                   # Main application
│   └── main.tsx                  # Application entry point
├── package.json                  # Frontend dependencies
└── README.md                     # This file
```

## 🔧 Development

### Adding New Features

1. **Backend**: Add routes in `backend/routes/`, update models in `backend/models/`
2. **Frontend**: Create components in `src/components/`, add API calls in `src/utils/api.js`

### Testing

The application includes comprehensive error handling and validation:
- Input validation on both client and server sides
- Network error handling with retry mechanisms
- Loading states and user feedback
- Form validation with real-time error messages

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📞 Support

If you have any questions or run into issues, please:
1. Check the existing issues in the repository
2. Create a new issue with detailed information
3. Include steps to reproduce any bugs

---

**Happy Planting! 🌱**
