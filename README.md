# 🚖 Mongol Taxi

Complete taxi/ride-sharing platform for Mongolia with mobile apps, backend API, and admin panel.

## 🌐 Live Demo

- **Website**: [mongoltaxi.mn](http://mongoltaxi.mn)
- **API**: [mongoltaxi.mn/api](http://mongoltaxi.mn/api)
- **Admin Panel**: [admin.mongoltaxi.mn](http://admin.mongoltaxi.mn) (coming soon)

## 📱 Features

### For Passengers (User App)
- 🚗 Taxi booking with real-time tracking
- 🚌 Carpool matching and booking
- 📦 P2P package delivery
- 💰 Negotiation-based pricing
- 🗺️ Enhanced maps with Mongolia locations

### For Drivers (Driver App)
- 📍 Real-time location tracking
- 💬 In-app chat with passengers
- 💵 Earnings tracking
- 🔔 Push notifications

### Backend & Admin
- 🌐 Bilingual landing page (Mongolian/English)
- 📊 Real-time admin dashboard
- 🗄️ MongoDB database with 22 Mongolia locations
- ⚡ Socket.IO for real-time features
- 🔐 User authentication and management

## 🏗️ Architecture

```
├── mt-backend/              # Node.js/Express API server
├── mongol_taxi_flutter/     # Flutter user mobile app
├── mongol_taxi_driver/      # Android driver app
├── admin-panel-next/        # Next.js admin dashboard
└── user-app-main/          # Legacy Android user app
```

## 🚀 Quick Start

### Local Development

1. **Backend Setup**
```bash
cd mt-backend
npm install
node server.js
```

2. **Flutter App**
```bash
cd mongol_taxi_flutter
flutter pub get
flutter run
```

3. **Admin Panel**
```bash
cd admin-panel-next/mongol-taxi-enhancement
npm install
npm run dev
```

### Production Deployment

The project includes GitHub Actions for automatic deployment to Digital Ocean:

1. Push to `main` branch triggers deployment
2. Deploys to [mongoltaxi.mn](http://mongoltaxi.mn)
3. Automatic service restart and health checks

## 🌍 Geographic Coverage

Complete coverage of Mongolia's administrative divisions:
- **21 Aimags** (provinces)
- **Ulaanbaatar** (capital city)
- Detailed geographic data for routing and location services

## 🛠️ Tech Stack

- **Backend**: Node.js, Express.js, MongoDB, Socket.IO
- **Mobile**: Flutter (iOS/Android), Native Android
- **Admin**: Next.js, React, TypeScript
- **Frontend**: React, Vite, Tailwind CSS
- **Infrastructure**: Digital Ocean, PM2, Nginx
- **CI/CD**: GitHub Actions

## 📊 Current Status

✅ **Production Ready**
- Backend API deployed and running
- Landing page live at mongoltaxi.mn
- Mobile apps built and tested
- Real-time features operational
- Geographic data fully integrated

🔄 **In Progress**
- Admin panel deployment
- SSL certificate setup
- Domain DNS configuration

## 🤝 Contributing

This is a private commercial project. For development access, contact the team.

## 📞 Support

- **Technical Issues**: Check PM2 logs with `pm2 logs mongoltaxi-backend`
- **Deployment**: GitHub Actions handle automatic deployment
- **Monitoring**: Real-time monitoring via admin panel

---

**Built with ❤️ for Mongolia's transportation needs**