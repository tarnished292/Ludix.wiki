# PlayPort Wiki

## Table of Contents
- [[Introduction](https://claude.ai/chat/b9770f88-edb5-488e-8511-9e871cf68b0c#introduction)](#introduction)
- [[Features](https://claude.ai/chat/b9770f88-edb5-488e-8511-9e871cf68b0c#features)](#features)
- [[Tech Stack](https://claude.ai/chat/b9770f88-edb5-488e-8511-9e871cf68b0c#tech-stack)](#tech-stack)
- [[Getting Started](https://claude.ai/chat/b9770f88-edb5-488e-8511-9e871cf68b0c#getting-started)](#getting-started)
- [[API Documentation](https://claude.ai/chat/b9770f88-edb5-488e-8511-9e871cf68b0c#api-documentation)](#api-documentation)
- [[Frontend Architecture](https://claude.ai/chat/b9770f88-edb5-488e-8511-9e871cf68b0c#frontend-architecture)](#frontend-architecture)
- [[Database Schema](https://claude.ai/chat/b9770f88-edb5-488e-8511-9e871cf68b0c#database-schema)](#database-schema)
- [[Authentication](https://claude.ai/chat/b9770f88-edb5-488e-8511-9e871cf68b0c#authentication)](#authentication)
- [[Deployment](https://claude.ai/chat/b9770f88-edb5-488e-8511-9e871cf68b0c#deployment)](#deployment)
- [[Contributing](https://claude.ai/chat/b9770f88-edb5-488e-8511-9e871cf68b0c#contributing)](#contributing)
- [[Troubleshooting](https://claude.ai/chat/b9770f88-edb5-488e-8511-9e871cf68b0c#troubleshooting)](#troubleshooting)

---

## Introduction

**PlayPort** is a comprehensive digital game marketplace that enables users to discover, purchase, and manage their gaming library. The platform combines modern web technologies with intuitive design to create a seamless gaming commerce experience.

### Vision
To become the premier destination for digital game distribution, offering developers a robust platform to showcase their games while providing gamers with an exceptional discovery and purchasing experience.

### Key Objectives
- **Discovery**: Help users find games tailored to their preferences
- **Commerce**: Provide secure, reliable game purchasing and distribution
- **Community**: Build a platform for gamers to share reviews and recommendations
- **Developer Support**: Offer tools and analytics for game developers and publishers

---

## Features

### For Gamers
- **Game Discovery**: Browse curated collections, trending titles, and personalized recommendations
- **Advanced Search**: Filter games by genre, price, platform, rating, and release date
- **User Reviews**: Read and write detailed game reviews with rating system
- **Wishlist Management**: Save games for future purchase with price tracking
- **Library Management**: Organize purchased games with categories and collections
- **Secure Payments**: Multiple payment options with encrypted transactions
- **Download Management**: Direct game downloads with resume capability

### For Developers
- **Game Publishing**: Upload and manage game listings with rich media support
- **Analytics Dashboard**: Track sales, user engagement, and performance metrics
- **Revenue Management**: Monitor earnings with detailed financial reporting
- **Marketing Tools**: Promotional campaigns and discount management
- **Developer API**: Integration capabilities for external tools and services

### Platform Features
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Real-time Updates**: Live notifications for purchases, updates, and promotions
- **Social Features**: User profiles, friend systems, and game sharing
- **Recommendation Engine**: AI-powered game suggestions based on user behavior
- **Multi-language Support**: Localization for global market reach

---

## Tech Stack

### Frontend
- **React 18+**: Modern component-based UI framework
- **Tailwind CSS**: Utility-first CSS framework for responsive design
- **React Router v6**: Client-side routing and navigation
- **Axios**: HTTP client for API communication
- **React Query**: Data fetching, caching, and state management
- **Framer Motion**: Smooth animations and transitions
- **React Hook Form**: Form handling and validation

### Backend
- **Node.js**: JavaScript runtime environment
- **Express.js**: Web application framework
- **TypeScript**: Type-safe JavaScript development
- **JWT**: JSON Web Token authentication
- **Bcrypt**: Password hashing and security
- **Multer**: File upload handling
- **Helmet**: Security middleware
- **Rate Limiting**: API request throttling

### Database & Storage
- **PostgreSQL**: Primary relational database
- **Neon**: Cloud PostgreSQL provider
- **Redis**: Session storage and caching
- **AWS S3**: Game file and media storage
- **Cloudinary**: Image optimization and CDN

### DevOps & Tools
- **Docker**: Containerization for development and deployment
- **GitHub Actions**: CI/CD pipeline automation
- **ESLint & Prettier**: Code formatting and linting
- **Jest**: Unit and integration testing
- **Postman**: API testing and documentation

---

## Getting Started

### Prerequisites
- Node.js (v16 or higher)
- PostgreSQL (v13 or higher)
- Git
- npm or yarn package manager

### Installation

1. **Clone the repository:**
```bash
git clone https://github.com/poison291/playport.git
cd playport
```

2. **Install dependencies:**
```bash
# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install
```

3. **Environment Configuration:**

Create `.env` files in both frontend and backend directories:

**Backend `.env`:**
```env
# Database
DATABASE_URL=postgresql://username:password@localhost:5432/playport
NEON_DATABASE_URL=your_neon_connection_string

# Authentication
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRES_IN=7d

# External Services
CLOUDINARY_CLOUD_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Payment Processing
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_webhook_secret

# Email Service
EMAIL_SERVICE_API_KEY=your_email_service_key
EMAIL_FROM=noreply@playport.com

# Server Configuration
PORT=3001
NODE_ENV=development
```

**Frontend `.env`:**
```env
REACT_APP_API_BASE_URL=http://localhost:3001/api
REACT_APP_STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
REACT_APP_CLOUDINARY_CLOUD_NAME=your_cloudinary_name
```

4. **Database Setup:**
```bash
# Run database migrations
cd backend
npm run migrate

# Seed initial data
npm run seed
```

5. **Start Development Servers:**
```bash
# Start backend server (runs on port 3001)
cd backend
npm run dev

# Start frontend server (runs on port 3000)
cd frontend
npm start
```

---

## API Documentation

### Base URL
```
http://localhost:3001/api
```

### Authentication Endpoints

#### POST `/api/auth/register`
Register a new user account.

**Request Body:**
```json
{
  "username": "string",
  "email": "string",
  "password": "string",
  "confirmPassword": "string",
  "userType": "gamer" | "developer"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid",
      "username": "string",
      "email": "string",
      "userType": "string",
      "createdAt": "timestamp"
    },
    "token": "jwt_token"
  }
}
```

#### POST `/api/auth/login`
Authenticate user and receive access token.

**Request Body:**
```json
{
  "email": "string",
  "password": "string"
}
```

#### POST `/api/auth/logout`
Invalidate user session.

#### POST `/api/auth/refresh`
Refresh expired JWT token.

### Game Endpoints

#### GET `/api/games`
Retrieve paginated list of games.

**Query Parameters:**
- `page` (number): Page number (default: 1)
- `limit` (number): Items per page (default: 20)
- `genre` (string): Filter by genre
- `platform` (string): Filter by platform
- `minPrice` (number): Minimum price filter
- `maxPrice` (number): Maximum price filter
- `sortBy` (string): Sort criteria (price, rating, releaseDate)
- `sortOrder` (string): asc or desc

**Response:**
```json
{
  "success": true,
  "data": {
    "games": [
      {
        "id": "uuid",
        "title": "string",
        "description": "string",
        "price": "number",
        "discountPrice": "number",
        "genre": ["string"],
        "platform": ["string"],
        "rating": "number",
        "images": ["string"],
        "releaseDate": "date",
        "developer": {
          "id": "uuid",
          "name": "string"
        }
      }
    ],
    "pagination": {
      "currentPage": "number",
      "totalPages": "number",
      "totalItems": "number",
      "hasNext": "boolean",
      "hasPrev": "boolean"
    }
  }
}
```

#### GET `/api/games/:id`
Get detailed information about a specific game.

#### POST `/api/games` (Developer only)
Create a new game listing.

**Request Body:**
```json
{
  "title": "string",
  "description": "string",
  "price": "number",
  "genre": ["string"],
  "platform": ["string"],
  "systemRequirements": {
    "minimum": "object",
    "recommended": "object"
  },
  "images": ["string"],
  "trailerUrl": "string",
  "gameFile": "file"
}
```

#### PUT `/api/games/:id` (Developer only)
Update existing game information.

#### DELETE `/api/games/:id` (Developer only)
Remove a game from the marketplace.

### User Management

#### GET `/api/users/profile`
Get current user profile information.

#### PUT `/api/users/profile`
Update user profile.

#### GET `/api/users/library`
Get user's purchased games.

#### GET `/api/users/wishlist`
Get user's wishlist.

#### POST `/api/users/wishlist/:gameId`
Add game to wishlist.

#### DELETE `/api/users/wishlist/:gameId`
Remove game from wishlist.

### Order & Payment

#### POST `/api/orders`
Create a new order.

**Request Body:**
```json
{
  "items": [
    {
      "gameId": "uuid",
      "price": "number"
    }
  ],
  "paymentMethodId": "string"
}
```

#### GET `/api/orders`
Get user's order history.

#### GET `/api/orders/:id`
Get specific order details.

### Reviews & Ratings

#### POST `/api/games/:gameId/reviews`
Submit a game review.

**Request Body:**
```json
{
  "rating": "number (1-5)",
  "title": "string",
  "content": "string"
}
```

#### GET `/api/games/:gameId/reviews`
Get reviews for a specific game.

#### PUT `/api/reviews/:reviewId`
Update user's own review.

#### DELETE `/api/reviews/:reviewId`
Delete user's own review.

### Search & Discovery

#### GET `/api/search`
Search games with advanced filters.

**Query Parameters:**
- `q` (string): Search query
- `category` (string): Search category
- `filters` (object): Advanced filters

#### GET `/api/recommendations`
Get personalized game recommendations.

### Developer Analytics

#### GET `/api/developer/dashboard`
Get developer dashboard data.

#### GET `/api/developer/sales`
Get sales analytics and reports.

#### GET `/api/developer/games/:gameId/analytics`
Get specific game performance analytics.

---

## Frontend Architecture

### Component Structure
```
src/
├── components/
│   ├── common/           # Reusable UI components
│   ├── game/            # Game-related components
│   ├── user/            # User profile and auth components
│   └── layout/          # Layout and navigation components
├── pages/               # Route-based page components
├── hooks/               # Custom React hooks
├── services/            # API service functions
├── utils/               # Utility functions
├── context/             # React context providers
└── styles/              # Global styles and Tailwind config
```

### State Management
- **React Query**: Server state management and caching
- **Context API**: Global application state (user authentication, theme)
- **Local State**: Component-specific state with useState/useReducer

### Routing Strategy
```javascript
// Main routing structure
const routes = [
  { path: '/', component: HomePage },
  { path: '/games', component: GameBrowser },
  { path: '/games/:id', component: GameDetails },
  { path: '/user/profile', component: UserProfile, protected: true },
  { path: '/user/library', component: GameLibrary, protected: true },
  { path: '/developer/dashboard', component: DeveloperDashboard, role: 'developer' }
];
```

---

## Database Schema

### Core Tables

#### users
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  username VARCHAR(50) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  user_type VARCHAR(20) DEFAULT 'gamer',
  avatar_url VARCHAR(500),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  is_active BOOLEAN DEFAULT true
);
```

#### games
```sql
CREATE TABLE games (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title VARCHAR(255) NOT NULL,
  slug VARCHAR(255) UNIQUE NOT NULL,
  description TEXT,
  price DECIMAL(10,2) NOT NULL,
  discount_price DECIMAL(10,2),
  genre TEXT[], -- Array of genres
  platform TEXT[], -- Array of platforms
  developer_id UUID REFERENCES users(id),
  release_date DATE,
  system_requirements JSONB,
  images TEXT[], -- Array of image URLs
  trailer_url VARCHAR(500),
  download_url VARCHAR(500),
  file_size BIGINT, -- File size in bytes
  rating DECIMAL(3,2) DEFAULT 0,
  review_count INTEGER DEFAULT 0,
  is_published BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

#### orders
```sql
CREATE TABLE orders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  total_amount DECIMAL(10,2) NOT NULL,
  status VARCHAR(20) DEFAULT 'pending',
  payment_intent_id VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

#### order_items
```sql
CREATE TABLE order_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id UUID REFERENCES orders(id),
  game_id UUID REFERENCES games(id),
  price DECIMAL(10,2) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);
```

#### reviews
```sql
CREATE TABLE reviews (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  game_id UUID REFERENCES games(id),
  rating INTEGER CHECK (rating >= 1 AND rating <= 5),
  title VARCHAR(255),
  content TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(user_id, game_id)
);
```

#### wishlists
```sql
CREATE TABLE wishlists (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  game_id UUID REFERENCES games(id),
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(user_id, game_id)
);
```

### Indexing Strategy
```sql
-- Performance optimization indexes
CREATE INDEX idx_games_genre ON games USING GIN (genre);
CREATE INDEX idx_games_platform ON games USING GIN (platform);
CREATE INDEX idx_games_price ON games (price);
CREATE INDEX idx_games_rating ON games (rating DESC);
CREATE INDEX idx_games_release_date ON games (release_date DESC);
CREATE INDEX idx_orders_user_id ON orders (user_id);
CREATE INDEX idx_reviews_game_id ON reviews (game_id);
```

---

## Authentication

### JWT Implementation
PlayPort uses JSON Web Tokens (JWT) for stateless authentication with the following flow:

1. **Registration/Login**: User provides credentials
2. **Token Generation**: Server creates signed JWT with user payload
3. **Token Storage**: Frontend stores token in httpOnly cookie (production) or localStorage (development)
4. **Request Authentication**: Token sent in Authorization header
5. **Token Validation**: Server verifies token signature and expiration

### Security Measures
- **Password Hashing**: bcrypt with salt rounds of 12
- **JWT Expiration**: Short-lived tokens (15 minutes) with refresh tokens
- **Rate Limiting**: Login attempt restrictions
- **HTTPS Only**: Secure token transmission in production
- **CORS Configuration**: Restricted cross-origin requests

---

## Deployment

### Production Environment Setup

#### Backend Deployment (Node.js/Express)
```dockerfile
# Dockerfile for backend
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3001
CMD ["npm", "start"]
```

#### Frontend Deployment (React)
```dockerfile
# Dockerfile for frontend
FROM node:18-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

#### Docker Compose Configuration
```yaml
version: '3.8'
services:
  backend:
    build: ./backend
    ports:
      - "3001:3001"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=${DATABASE_URL}
    depends_on:
      - redis

  frontend:
    build: ./frontend
    ports:
      - "80:80"
    depends_on:
      - backend

  redis:
    image: redis:alpine
    ports:
      - "6379:6379"
```

### Environment Variables (Production)
```env
# Backend Production Environment
NODE_ENV=production
PORT=3001
DATABASE_URL=your_production_database_url
REDIS_URL=your_redis_url
JWT_SECRET=your_secure_jwt_secret
STRIPE_SECRET_KEY=your_live_stripe_key
CLOUDINARY_CLOUD_NAME=your_cloudinary_name
EMAIL_SERVICE_API_KEY=your_email_service_key
```

---

## Contributing

### Development Workflow

1. **Fork the repository** and create a feature branch
2. **Follow coding standards**: ESLint and Prettier configurations
3. **Write tests** for new features and bug fixes
4. **Update documentation** for API changes
5. **Submit pull request** with detailed description

### Code Standards
- **JavaScript/TypeScript**: ES6+ features, async/await pattern
- **React**: Functional components with hooks
- **CSS**: Tailwind utility classes, responsive design patterns
- **Database**: Proper indexing, optimized queries
- **API**: RESTful conventions, consistent error handling

### Testing Requirements
```bash
# Run test suites
npm run test:unit        # Unit tests
npm run test:integration # Integration tests
npm run test:e2e         # End-to-end tests
npm run test:coverage    # Coverage report
```

### Git Commit Convention
```
feat: add user wishlist functionality
fix: resolve payment processing error
docs: update API documentation
test: add unit tests for game service
refactor: optimize database queries
```

---

## Troubleshooting

### Common Issues

#### Database Connection Errors
```bash
# Check PostgreSQL service status
systemctl status postgresql

# Verify connection string format
DATABASE_URL=postgresql://username:password@host:port/database
```

#### API Authentication Issues
- Verify JWT token format in Authorization header
- Check token expiration and refresh mechanism
- Ensure CORS settings allow frontend domain

#### File Upload Problems
- Check Cloudinary configuration and API limits
- Verify multer middleware setup for file handling
- Ensure proper file type validation

#### Performance Optimization
```sql
-- Analyze slow queries
EXPLAIN ANALYZE SELECT * FROM games WHERE genre @> ARRAY['action'];

-- Monitor database performance
SELECT * FROM pg_stat_activity;
```

### Support Resources
- **GitHub Issues**: Bug reports and feature requests
- **Documentation**: Comprehensive API and setup guides
- **Community Discord**: Developer discussions and support
- **Email Support**: technical-support@playport.com

---

## License

MIT License - see LICENSE file for details.

## Acknowledgments

- React and Express communities for excellent frameworks
- Neon for reliable PostgreSQL hosting
- Stripe for secure payment processing
- All contributors and beta testers

---

*Last updated: September 2025*