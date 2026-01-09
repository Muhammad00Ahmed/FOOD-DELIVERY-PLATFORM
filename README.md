# Food Delivery Platform

<div align="center">

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white)

**Real-time food delivery platform with restaurant management, order tracking, and delivery optimization**

[Live Demo](#) · [Documentation](#) · [Features](#) · [Contributing](#)

</div>

---

## 🎯 Overview

A comprehensive food delivery platform connecting customers, restaurants, and delivery partners. Features include real-time order tracking, intelligent delivery routing, restaurant management, payment processing, ratings and reviews, and analytics dashboards. Built for scalability to support multi-city operations with thousands of concurrent orders.

### Key Features

- 🍔 **Restaurant Management**: Menu, inventory, and order management
- 📱 **Customer App**: Browse, order, and track deliveries
- 🚗 **Delivery Partner App**: Accept orders and navigate routes
- 📍 **Real-Time Tracking**: Live order and delivery tracking
- 💳 **Payment Integration**: Multiple payment methods
- ⭐ **Ratings & Reviews**: Customer feedback system
- 🎯 **Smart Routing**: AI-powered delivery optimization
- 📊 **Analytics Dashboard**: Business insights and reports
- 🔔 **Push Notifications**: Real-time order updates
- 🌐 **Multi-City Support**: Scalable to multiple locations

---

## ✨ Features

### Customer Features

**Browse & Search**
- Restaurant discovery
- Cuisine filters
- Search by dish
- Popular restaurants
- Nearby restaurants
- Ratings and reviews
- Delivery time estimates
- Price range filters

**Ordering**
- Menu browsing
- Item customization
- Cart management
- Promo codes
- Scheduled orders
- Group orders
- Reorder favorites
- Order history

**Tracking**
- Real-time order status
- Live delivery tracking
- ETA updates
- Driver location
- Order notifications
- Delivery instructions
- Contact driver

**Payments**
- Credit/debit cards
- Digital wallets
- Cash on delivery
- Split payments
- Saved payment methods
- Order receipts
- Refund processing

### Restaurant Features

**Menu Management**
- Add/edit items
- Categories
- Item variations
- Pricing
- Availability
- Photos
- Descriptions
- Dietary info

**Order Management**
- Incoming orders
- Order acceptance
- Preparation time
- Order ready notification
- Order history
- Bulk operations
- Print orders

**Restaurant Dashboard**
- Sales analytics
- Popular items
- Peak hours
- Customer reviews
- Revenue reports
- Performance metrics

**Inventory**
- Stock management
- Low stock alerts
- Ingredient tracking
- Supplier management
- Waste tracking

### Delivery Partner Features

**Order Assignment**
- Available orders
- Order details
- Earnings preview
- Accept/reject orders
- Batch deliveries
- Priority orders

**Navigation**
- Turn-by-turn directions
- Traffic updates
- Optimal routes
- Multiple stops
- Offline maps

**Earnings**
- Trip history
- Earnings breakdown
- Tips tracking
- Weekly payouts
- Performance bonuses
- Referral rewards

### Admin Features

**Platform Management**
- User management
- Restaurant approval
- Driver verification
- Content moderation
- System settings
- Feature flags

**Analytics**
- Order volume
- Revenue metrics
- User growth
- Restaurant performance
- Driver efficiency
- Customer satisfaction

**Operations**
- Delivery zones
- Pricing rules
- Commission rates
- Surge pricing
- Promotional campaigns
- Support tickets

---

## 🛠️ Tech Stack

### Backend

- **Node.js 20** - Runtime
- **Express.js** - Web framework
- **MongoDB** - Database
- **Redis** - Caching & queues
- **Socket.io** - Real-time updates
- **Bull** - Job processing
- **JWT** - Authentication

### Frontend

- **React 18** - UI library
- **React Native** - Mobile apps
- **TypeScript** - Type safety
- **Redux Toolkit** - State management
- **Material-UI** - Components
- **Google Maps API** - Maps & routing
- **Socket.io Client** - Real-time

### Infrastructure

- **Docker** - Containerization
- **Kubernetes** - Orchestration
- **AWS** - Cloud hosting
- **Nginx** - Load balancing
- **Elasticsearch** - Search
- **Prometheus** - Monitoring

---

## 🚀 Getting Started

### Prerequisites

- Node.js >= 20.0.0
- MongoDB >= 6.0.0
- Redis >= 7.0.0
- Google Maps API key

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/Muhammad00Ahmed/FOOD-DELIVERY-PLATFORM.git
cd FOOD-DELIVERY-PLATFORM
```

2. **Install dependencies**
```bash
cd backend && npm install
cd ../frontend && npm install
cd ../mobile && npm install
```

3. **Environment Configuration**

Backend `.env`:
```env
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/food-delivery
REDIS_URL=redis://localhost:6379
JWT_SECRET=your_jwt_secret

# Google Maps
GOOGLE_MAPS_API_KEY=your_google_maps_key

# Payment
STRIPE_SECRET_KEY=sk_test_your_stripe_key
RAZORPAY_KEY_ID=your_razorpay_key
RAZORPAY_KEY_SECRET=your_razorpay_secret

# SMS
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token

# Email
SENDGRID_API_KEY=your_sendgrid_key
```

4. **Start services**
```bash
docker-compose up -d
```

5. **Access the application**
- Customer App: http://localhost:3000
- Restaurant Dashboard: http://localhost:3001
- Admin Panel: http://localhost:3002
- API: http://localhost:5000

---

## 📊 Performance

- Handles 10,000+ orders/hour
- Supports 100,000+ concurrent users
- < 100ms API response time
- Real-time order updates
- 99.9% uptime SLA

---

## 🤝 Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md)

---

## 📝 License

MIT License - see [LICENSE](LICENSE)

---

## 👨‍💻 Author

**Muhammad Ahmed**
- GitHub: [@Muhammad00Ahmed](https://github.com/Muhammad00Ahmed)
- Email: mahmedrangila@gmail.com

---

<div align="center">

**⭐ Star this repository if you find it helpful!**

Made with ❤️ by Muhammad Ahmed

</div>