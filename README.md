# ArtMarket - Online Art Marketplace

A full-stack online art marketplace with three user roles: **Artist**, **Collector**, and **Delivery Personnel**. Built with React frontend and Flask + PostgreSQL backend.

## 🎨 Features

### Multi-Role System
- **Artists**: Upload/manage artworks, handle sales, confirm orders
- **Collectors**: Browse art, wishlist, shopping cart, checkout, order tracking  
- **Delivery Personnel**: Manage deliveries, update delivery status

### Core Functionality
- JWT-based authentication with role-based access control
- Image upload with Cloudinary integration (resize & optimization)
- Shopping cart and checkout system
- Order management workflow
- Delivery tracking system
- Email notifications via Postmark
- RESTful API with Swagger documentation

## 🏗️ Architecture

### Backend (Flask)
```
backend/
├── app/
│   ├── models/          # Database models
│   ├── routes/          # API endpoints
│   ├── utils/           # Utilities (auth, image, email)
│   └── __init__.py      # App factory
├── migrations/          # Database migrations
├── run.py              # Application entry point
└── requirements.txt    # Dependencies
```

### Frontend (React)
```
frontend/
├── src/
│   ├── components/     # Reusable components
│   ├── pages/         # Page components
│   ├── context/       # React contexts
│   ├── utils/         # API utilities
│   └── styles/        # CSS files
└── package.json       # Dependencies
```

## 🚀 Quick Start

### 1. Backend Setup

```bash
cd backend

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your database and API credentials

# Initialize database
python init_db.py

# Run server
python run.py
```

Server runs on `http://localhost:5000`
API docs: `http://localhost:5000/docs/`

### 2. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

Frontend runs on `http://localhost:3000`

## 🔧 Configuration

### Environment Variables (.env)
```env
# Database
DATABASE_URL=postgresql://username:password@localhost:5432/artmarket_db

# JWT Secret
JWT_SECRET_KEY=your-super-secret-jwt-key

# Cloudinary (Image uploads)
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Postmark (Email notifications)
POSTMARK_API_TOKEN=your_postmark_token
```

## 📊 Database Schema

### Core Models
- **User**: Multi-role user system (Artist/Collector/Delivery)
- **Artwork**: Art pieces with images and metadata
- **Order**: Purchase orders with status tracking
- **Cart**: Shopping cart functionality
- **Wishlist**: Favorite artworks
- **Delivery**: Delivery tracking and management

### Relationships
- Users have roles determining access permissions
- Artists own multiple artworks
- Collectors have orders, cart, and wishlist
- Orders link collectors and artists
- Deliveries track order fulfillment

## 🔐 Authentication & Authorization

### JWT-Based Auth
- Secure token-based authentication
- Role-based access control (RBAC)
- Protected routes for different user types

### Role Permissions
| Feature | Artist | Collector | Delivery |
|---------|--------|-----------|----------|
| Browse Artworks | ✅ | ✅ | ❌ |
| Upload Artworks | ✅ | ❌ | ❌ |
| Shopping Cart | ❌ | ✅ | ❌ |
| Order Management | ✅ (Sales) | ✅ (Purchases) | ❌ |
| Delivery Management | ❌ | ❌ | ✅ |

## 🛒 Order Workflow

1. **Collector** adds artworks to cart
2. **Collector** checks out (creates orders per artist)
3. **Artist** receives order notification
4. **Artist** confirms order
5. **Artist** dispatches order
6. **Delivery Person** picks up and delivers
7. **Collector** receives delivery updates

## 📧 Email Notifications

Automated emails sent for:
- Order confirmation
- Order dispatch
- Delivery status updates

## 🖼️ Image Handling

- Upload to Cloudinary with optimization
- Automatic resizing (max 1200x1200px)
- Format conversion to JPEG
- Quality optimization for web

## 📱 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/profile` - Get user profile

### Artworks
- `GET /api/artworks` - List artworks (with pagination/filtering)
- `POST /api/artworks` - Create artwork (Artists only)
- `PUT /api/artworks/{id}` - Update artwork (Artists only)
- `DELETE /api/artworks/{id}` - Delete artwork (Artists only)

### Shopping & Orders
- `GET /api/cart` - Get cart (Collectors only)
- `POST /api/cart/items` - Add to cart (Collectors only)
- `POST /api/orders/checkout` - Checkout (Collectors only)
- `PUT /api/orders/{id}/confirm` - Confirm order (Artists only)

### Delivery
- `GET /api/delivery/available` - Available deliveries (Delivery only)
- `POST /api/delivery/assign` - Assign delivery (Delivery only)
- `PUT /api/delivery/{id}/update-status` - Update status (Delivery only)

## 🧪 Testing

### Run API Tests
```bash
cd backend
python test_api.py
```

### Sample Data
Initialize with sample users and artworks:
```bash
python init_db.py
```

**Sample Credentials:**
- Artist: `artist@artmarket.com` / `password123`
- Collector: `collector@artmarket.com` / `password123`
- Delivery: `delivery@artmarket.com` / `password123`

## 🚀 Production Deployment

### Backend
1. Set production environment variables
2. Use production database (PostgreSQL)
3. Configure CORS for frontend domain
4. Set up SSL/HTTPS
5. Use production WSGI server (Gunicorn)

### Frontend
1. Build production bundle: `npm run build`
2. Deploy to static hosting (Vercel, Netlify)
3. Update API base URL for production

## 📚 Documentation

- **API Documentation**: Available at `/docs/` when server is running
- **Setup Guide**: See `SETUP_GUIDE.md`
- **API Reference**: See `API_DOCUMENTATION.md`

## 🛠️ Tech Stack

### Backend
- **Flask** - Web framework
- **Flask-RESTful** - REST API framework
- **SQLAlchemy** - ORM
- **PostgreSQL** - Database
- **JWT** - Authentication
- **Cloudinary** - Image storage
- **Postmark** - Email service
- **Swagger** - API documentation

### Frontend
- **React** - UI framework
- **React Router** - Routing
- **Context API** - State management
- **Tailwind CSS** - Styling
- **Vite** - Build tool

## 🤝 Contributing

1. Fork the repository
2. Create feature branch: `git checkout -b feature/new-feature`
3. Commit changes: `git commit -am 'Add new feature'`
4. Push to branch: `git push origin feature/new-feature`
5. Submit pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For issues and questions:
1. Check the documentation
2. Review API endpoints at `/docs/`
3. Run test script to verify setup
4. Create an issue with detailed description

---

**ArtMarket** - Connecting artists, collectors, and delivery services in one seamless platform. 🎨✨# ArtMarket
